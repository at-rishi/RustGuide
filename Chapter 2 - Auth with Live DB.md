# Chapter 2 — Auth with Live DB (Signup + Login)

> **Prerequisite:** you can connect to a DB, create tables, and run CRUD functions that take `&SqlitePool` ([[Chapter 1 - DB Connection Project]] + the [[Chapter 1 - Exercises#❗ Final checkpoint]]).
>
> In this chapter we attach the DB from Chapter 1 to a real HTTP server and implement **signup** and **login** with secure password storage and a JWT token for protected routes.

---

## 0. The auth mental model (read this first)

Three separate concerns, don't mix them up:

1. **Password storage** — never store plaintext. Store a one-way *hash*.
2. **Session / identity** — after login, the client must prove "I am user X" on every protected request.
3. **Transport of that proof** — we use a **JWT**: a signed token the client sends in the `Authorization` header.

The flow:

```
SIGNUP: client sends email + password
        → server hashes password (argon2) → stores (email, hash) in DB
        → returns "user created" (+ optionally logs you in immediately)

LOGIN: client sends email + password
       → server looks up stored hash → verifies against the password
       → if ok: server signs a JWT containing {user_id, exp}
       → returns {token}

PROTECTED ROUTE (e.g. GET /me):
       client sends "Authorization: Bearer <token>"
       → server verifies token signature + expiry
       → extracts user_id → uses it however it needs (e.g. fetch that user)
```

**Why JWT over server-side sessions?** JWTs are stateless — the server doesn't keep a session table; it just verifies a signature. That scales easily and is the common choice for JSON APIs. The honest trade-off: a leaked token is valid until it expires (no easy "logout/kill" without extra work like a denial list or short expiries). For learning + a typical API backend, JWT is the pragmatic default.

**Password hashing:** we use `argon2` — the OWASP-recommended hashing algorithm. It's deliberately slow so brute-forcing is expensive, and it's *salted* (random per-user salt), so two users with the same password get different hashes.

---

## 1. Set up the project (axum + sqlx)

```bash
cargo new authapi
cd authapi

cargo add tokio --features full
cargo add axum --features json
cargo add sqlx --features runtime-tokio,sqlite,macros,migrate
cargo add serde --features derive
cargo add serde_json
cargo add argon2 --features std
cargo add jsonwebtoken --features __internal_do_not_use
cargo add tower-http --features cors
cargo add chrono --features clock
```

> Substructure: `argon2` hashes passwords; `jsonwebtoken` signs/verifies JWT; `tower-http` gives us CORS for when a browser frontend calls us later; `chrono` for token expiry timestamps. jsonwebtoken's odd `__internal_do_not_use` feature is just how that crate exposes recent crypto — it's fine.

Your `Cargo.toml` should end up approx:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
axum = { version = "0.7", features = ["json"] }
sqlx = { version = "0.8", features = ["runtime-tokio", "sqlite", "macros", "migrate"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
argon2 = { version = "0.5", features = ["std"] }
jsonwebtoken = "9"
tower-http = { version = "0.6", features = ["cors"] }
chrono = { version = "0.4", features = ["clock"] }
```

---

## 2. Structure the app

We'll organize by concern (clean architecture — your style). A small but real layout:

```
authapi/
  src/
    main.rs          # startup: pool + router + listen
    db.rs            # pool setup + schema creation
    models.rs        # User struct + auth request/response structs
    auth.rs          # hashing, verifying, JWT encode/decode
    handlers.rs      # signup + login + me handlers
    state.rs         # AppState (the shared pool)
```

> **Why split files?** This mirrors how a real backend grows. `handlers.rs` = HTTP layer; `auth.rs` = security logic; `db.rs` = data access. When you later add more endpoints, you add handlers, not spaghetti. (For a truly clean setup you'd add separate `services/` and routes, but this keeps Chapter 2 within reach.)

Let me give you every file, fully written.

---

### `src/state.rs` — shared state sent to every handler

```rust
use sqlx::sqlite::SqlitePool;

// Handlers all need the DB pool. axum injects this automatically.
#[derive(Clone)]
pub struct AppState {
    pub pool: SqlitePool,
}
```

### `src/db.rs` — connection + schema

```rust
use sqlx::sqlite::{SqlitePool, SqlitePoolOptions};

pub async fn init_pool(database_url: &str) -> Result<SqlitePool, sqlx::Error> {
    let pool = SqlitePoolOptions::new()
        .max_connections(5)
        .connect(database_url)
        .await?;

    // Store argon2 password hashes (TEXT). Never the plaintext password.
    sqlx::query(
        "CREATE TABLE IF NOT EXISTS users (
            id            INTEGER PRIMARY KEY AUTOINCREMENT,
            email         TEXT    NOT NULL UNIQUE,
            password_hash TEXT    NOT NULL,
            created_at    TEXT    NOT NULL DEFAULT (datetime('now'))
        )",
    )
    .execute(&pool)
    .await?;

    Ok(pool)
}
```

### `src/models.rs` — data shapes

```rust
use serde::{Deserialize, Serialize};

// Matches the DB row (what we read from the users table).
#[derive(Debug, sqlx::FromRow)]
pub struct User {
    pub id: i64,
    pub email: String,
    pub password_hash: String,
}

// JSON body the client sends to /signup. Fields must match exactly.
#[derive(Debug, Deserialize)]
pub struct SignupRequest {
    pub email: String,
    pub password: String,
}

// JSON body the client sends to /login.
#[derive(Debug, Deserialize)]
pub struct LoginRequest {
    pub email: String,
    pub password: String,
}

// JSON body we send back on successful login (the token!).
#[derive(Debug, Serialize)]
pub struct AuthResponse {
    pub token: String,
    pub user_id: i64,
    pub email: String,
}

// JSON body for a generic error.
#[derive(Debug, Serialize)]
pub struct ErrorResponse {
    pub error: String,
}
```

### `src/auth.rs` — the security core

```rust
use argon2::{
    password_hash::{PasswordHash, PasswordHasher, PasswordVerifier, SaltString},
    Argon2,
};
use argon2::password_hash::rand_core::OsRng;
use jsonwebtoken::{decode, encode, DecodingKey, EncodingKey, Header, Validation, Algorithm};
use serde::{Deserialize, Serialize};
use chrono::{Utc, Duration};

// ---- Password hashing ----

pub fn hash_password(password: &str) -> Result<String, argon2::password_hash::Error> {
    let salt = SaltString::generate(&mut OsRng);            // random per user
    let argon2 = Argon2::default();                          // secure defaults
    Ok(argon2.hash_password(password.as_bytes(), &salt)?.to_string())
}

pub fn verify_password(password: &str, hash: &str) -> bool {
    if let Ok(parsed) = PasswordHash::new(hash) {
        Argon2::default()
            .verify_password(password.as_bytes(), &parsed)
            .is_ok()
    } else {
        false
    }
}

// ---- JWT ----

// What we put inside the token: who it is + when it expires.
#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: i64,          // subject = the user id
    pub exp: usize,        // expiry as unix timestamp
}

pub const JWT_SECRET: &str = "CHANGE_ME_to_a_long_random_secret"; // ⚠️ use env var in real life

pub fn create_token(user_id: i64) -> Result<String, jsonwebtoken::errors::Error> {
    let exp = (Utc::now() + Duration::hours(24)).timestamp() as usize; // valid 24h
    let claims = Claims { sub: user_id, exp };
    encode(
        &Header::new(Algorithm::HS256),
        &claims,
        &EncodingKey::from_secret(JWT_SECRET.as_bytes()),
    )
}

// Returns Ok(user_id) if the token is valid and unexpired.
pub fn verify_token(token: &str) -> Result<i64, jsonwebtoken::errors::Error> {
    let data = decode::<Claims>(
        token,
        &DecodingKey::from_secret(JWT_SECRET.as_bytes()),
        &Validation::new(Algorithm::HS256),
    )?;
    Ok(data.claims.sub)
}
```

> **JWT_SECRET**: this is the signing key — anyone who has it can forge tokens. In real code read it from an environment variable (e.g. `.env`), never commit it. For learning, a hardcoded one is fine — we'll flag it loudly.

### `src/handlers.rs` — the actual signup / login / me logic

```rust
use axum::{
    extract::{Path, State},
    http::StatusCode,
    Json,
};
use crate::{
    auth, db,
    models::{AuthResponse, ErrorResponse, LoginRequest, SignupRequest, User},
    state::AppState,
};

// ---- SIGNUP ----

pub async fn signup(
    State(state): State<AppState>,
    Json(body): Json<SignupRequest>,
) -> Result<Json<AuthResponse>, (StatusCode, Json<ErrorResponse>)> {
    // 1. Validate (minimal — real apps add email format + password strength).
    if body.email.is_empty() || body.password.len() < 8 {
        return Err((
            StatusCode::BAD_REQUEST,
            Json(ErrorResponse { error: "password must be >= 8 chars".into() }),
        ));
    }

    // 2. Hash the password (never store the plaintext).
    let hash = match auth::hash_password(&body.password) {
        Ok(h) => h,
        Err(_) => return Err((StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "hashing failed".into() }))),
    };

    // 3. Insert. Unique-email violation → 409 Conflict.
    let result = sqlx::query("INSERT INTO users (email, password_hash) VALUES (?, ?)")
        .bind(&body.email)
        .bind(&hash)
        .execute(&state.pool)
        .await;

    let insert = match result {
        Ok(r) => r,
        Err(e) => {
            // sqlite unique violation error code — email already taken
            if let sqlx::Error::Database(dbe) = &e {
                if dbe.is_unique_violation() {
                    return Err((StatusCode::CONFLICT, Json(ErrorResponse { error: "email already registered".into() })));
                }
            }
            return Err((StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "db error".into() })));
        }
    };

    let user_id = insert.last_insert_rowid();

    // 4. Issue a token so signup can also log you in immediately.
    let token = auth::create_token(user_id)
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "token failed".into() })))?;

    Ok(Json(AuthResponse { token, user_id, email: body.email }))
}

// ---- LOGIN ----

pub async fn login(
    State(state): State<AppState>,
    Json(body): Json<LoginRequest>,
) -> Result<Json<AuthResponse>, (StatusCode, Json<ErrorResponse>)> {
    // 1. Find the user by email.
    let user: Option<User> = sqlx::query_as::<_, User>(
        "SELECT id, email, password_hash FROM users WHERE email = ?",
    )
    .bind(&body.email)
    .fetch_optional(&state.pool)
    .await
    .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "db error".into() })))?;

    // 2. Verify the password against the stored hash.
    let Some(user) = user else {
        // Same message for "no user" and "wrong password" (don't reveal which) — good practice.
        return Err((StatusCode::UNAUTHORIZED, Json(ErrorResponse { error: "invalid email or password".into() })));
    };

    if !auth::verify_password(&body.password, &user.password_hash) {
        return Err((StatusCode::UNAUTHORIZED, Json(ErrorResponse { error: "invalid email or password".into() })));
    }

    // 3. Issue a token.
    let token = auth::create_token(user.id)
        .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "token failed".into() })))?;

    Ok(Json(AuthResponse { token, user_id: user.id, email: user.email }))
}

// ---- PROTECTED ROUTE (uses the token) ----

pub async fn me(
    State(state): State<AppState>,
    user_id: i64, // ← injected by the middleware we write below
) -> Result<Json<serde_json::Value>, (StatusCode, Json<ErrorResponse>)> {
    let row: Option<(i64, String)> = sqlx::query_as(
        "SELECT id, email FROM users WHERE id = ?",
    )
    .bind(user_id)
    .fetch_optional(&state.pool)
    .await
    .map_err(|_| (StatusCode::INTERNAL_SERVER_ERROR, Json(ErrorResponse { error: "db error".into() })))?;

    match row {
        Some((id, email)) => Ok(Json(serde_json::json!({ "id": id, "email": email }))),
        None => Err((StatusCode::NOT_FOUND, Json(ErrorResponse { error: "user not found".into() }))),
    }
}
```

### `src/main.rs` — the auth middleware + server wiring

We need middleware that extracts the `Authorization: Bearer <token>` header, verifies it, and passes `user_id` to the handler. In axum, we do this as a **handler wrapper (middleware via `axum::middleware::from_fn`)**:

```rust
mod auth;
mod db;
mod handlers;
mod models;
mod state;

use axum::{
    extract::State,
    http::{header, Request, StatusCode},
    middleware::{self, Next},
    response::Response,
    routing::{get, post},
    Router, Json,
};
use models::ErrorResponse;
use state::AppState;

// ---- Auth middleware: verify the Bearer token and inject user_id ----
async fn require_auth(
    State(state): State<AppState>,
    mut req: Request<axum::body::Body>,
    next: Next,
) -> Result<Response, (StatusCode, Json<ErrorResponse>)> {
    let header = req
        .headers()
        .get(header::AUTHORIZATION)
        .and_then(|v| v.to_str().ok())
        .and_then(|v| v.strip_prefix("Bearer "));

    let Some(token) = header else {
        return Err((StatusCode::UNAUTHORIZED, Json(ErrorResponse { error: "missing token".into() })));
    };

    let user_id = auth::verify_token(token)
        .map_err(|_| (StatusCode::UNAUTHORIZED, Json(ErrorResponse { error: "invalid or expired token".into() })))?;

    // Stuff user_id into request extensions so handlers can read it as an extractor.
    req.extensions_mut().insert(user_id);
    Ok(next.run(req).await)
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = db::init_pool("sqlite:auth.db").await?;
    let app_state = AppState { pool };

    let app = Router::new()
        .route("/signup", post(handlers::signup))
        .route("/login", post(handlers::login))
        // /me is wrapped in the auth middleware → requires a valid token
        .route("/me", get(handlers::me).route_layer(middleware::from_fn_with_state(app_state.clone(), require_auth)))
        .with_state(app_state);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    println!("🚀 Listening on http://127.0.0.1:3000");
    axum::serve(listener, app).await?;
    Ok(())
}
```

Wait — one fix: the `me` handler takes `user_id: i64` as an extractor, but axum routes extractors from *path/query/parts*, not request extensions, by default. To pull it from extensions we add a tiny extractor. Add this to `main.rs` (or `handlers.rs`):

```rust
use axum::extract::FromRequestParts;
use http::request::Parts;

// Extractor: reads user_id we stuffed into extensions in the middleware.
pub struct AuthUser(pub i64);

impl<S: Send + Sync> FromRequestParts<S> for AuthUser {
    type Rejection = (StatusCode, Json<ErrorResponse>);

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        parts
            .extensions
            .get::<i64>()
            .copied()
            .map(AuthUser)
            .ok_or((StatusCode::UNAUTHORIZED, Json(ErrorResponse { error: "not authenticated".into() })))
    }
}
```

Then change `me`'s signature to:

```rust
pub async fn me(
    State(state): State<AppState>,
    AuthUser(user_id): AuthUser,
) -> Result<Json<serde_json::Value>, (StatusCode, Json<ErrorResponse>)> {
    // ... same body as before ...
}
```

> **Why the middleware + custom extractor dance?** It keeps auth logic centralized: every protected route just declares `AuthUser(user_id)` and gets the identity for free, without each handler re-parsing headers. That's the pattern real axum apps use.

---

## 3. Run it & test with curl

```bash
cargo run
```

In a **second** terminal:

```bash
# 1. Signup a new user → prints a token
curl -X POST http://127.0.0.1:3000/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"supersecret"}'

# 2. Login → prints a (new) token
curl -X POST http://127.0.0.1:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"supersecret"}'

# 3. Call the protected route with the token (paste it, keep "Bearer ")
curl http://127.0.0.1:3000/me \
  -H "Authorization: Bearer <PASTE_TOKEN>"

# 4. Prove it's protected — no token → 401
curl http://127.0.0.1:3000/me

# 5. Wrong password → 401
curl -X POST http://127.0.0.1:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"wrong"}'

# 6. Duplicate signup → 409
curl -X POST http://127.0.0.1:3000/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"supersecret"}'
```

Expected results: 1 & 2 return `{token,user_id,email}`, 3 returns the user, 4 returns 401, 5 returns 401, 6 returns 409.

**Verify the hashing worked:** open `auth.db` and look at the `users` table. `password_hash` is a long `$argon2id$...` string — not `supersecret`. That's the whole point.

---

## 4. What you just built (recap)

| Concern | Where | What it does |
|---|---|---|
| Password hashing | `auth.rs` → `hash_password` / `verify_password` | Stores/checks argon2 hash, never plaintext |
| Signup | `handlers.rs` → `signup` | Hash + insert + return token (409 on dup email) |
| Login | `handlers.rs` → `login` | Lookup + verify + return token (401 on bad creds) |
| Token issuance | `auth.rs` → `create_token` | JWT with user_id + 24h expiry |
| Token check | `main.rs` → `require_auth` + `AuthUser` | Rejects missing/invalid tokens, injects user_id |
| Protected route | `handlers.rs` → `me` | Uses AuthUser to fetch the caller |

---

## 5. Level-up ideas (do at least one)

1. **`/logout`** — JWTs are stateless, so real logout needs a "denylist" table or short tokens. Try: add a `blacklisted_tokens` table, check it in `require_auth`.
2. **Password strength** in signup (min length, require a number). 
3. **Read the JWT_SECRET from an env var** using `std::env::var` + `dotenvy` crate instead of the hardcoded constant.
4. **Email format validation** (a simple `contains('@')` is a fine start).
5. **Rate limiting** login attempts with `tower_governor`, so you can't brute-force passwords.

---

*Test yourself → [[Chapter 2 - Exercises]]. See the syntax bits you'll reuse → [[Cheat Sheet]].*
