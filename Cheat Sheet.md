# Cheat Sheet

The tiny set of Rust syntax you'll reach for over and over. Keep this open while coding.

## Declaring things

```rust
let x = 5;              // immutable binding
let mut y = 5;          // mutable binding (rebindable)
let s: String = String::from("hi");   // type annotation after colon
let n = "hi".to_string();             // same thing
```

## Function signatures

```rust
fn add(a: i32, b: i32) -> i32 { a + b }   // last expression = return, no `return` needed

fn fallible() -> Result<i32, String> {    // may error
    Ok(42)                                 // or Err("...".into())
}
```

## The `?` operator

```rust
async fn get_user(pool: &Pool) -> Result<User, sqlx::Error> {
    let u: User = sqlx::query_as("SELECT ...").fetch_one(pool).await?;
    Ok(u)
}
// `?` = "if this errors, return the error now". Saves you from match-everything.
```

## Async

```rust
#[tokio::main]
async fn main() {
    let v = fetch_stuff().await;   // `.await` is REQUIRED; forgetting it = big bug
}
```

## Struct + impl

```rust
#[derive(Debug, sqlx::FromRow, serde::Serialize, serde::Deserialize)]  // auto-implement common things
struct User { id: i64, email: String }

impl User {
    fn label(&self) -> String { format!("{}", self.email) }   // &self => method
}
```

## Match

```rust
match find(1) {
    Some(v) => println!("{}", v),
    None => println!("nope"),
}
```

## Error-catching pattern used everywhere in this guide

```rust
let result = something_fallible().await;
match result {
    Ok(v) => { /* use v */ }
    Err(e) => { return Err((StatusCode::BAD_REQUEST, Json(...))); }
}
```

Or the short idiom: check-and-return with `else`:

```rust
let Some(user) = maybe_user else {
    return Err(...);   // early-return the fallback
};
// now `user` is in scope, guaranteed Some
```

## Common tweaks that trip people up

| I want... | But NOT this | Use this |
|---|---|---|
| Pass something without moving it | `fn f(s: String)` | `fn f(s: &String)` and call `f(&v)` |
| An optional value | `var x = null` | `Option<T>` → `Some(v)` / `None` |
| Accept any error | `Result<(), ??>` | `Result<(), Box<dyn std::error::Error>>` |
| Check nil | `if x == null` | `if let Some(v) = x { ... }` |
| A mutable copy without stealing | move | `.clone()` |
| Print debug info | `println!("{}", user)` (fails for structs) | `println!("{:?}", user)` (needs `#[derive(Debug)]`) |

## Cargo commands

```bash
cargo new name        # new project
cargo add crate       # add a dependency (edits Cargo.toml + downloads)
cargo build           # compile
cargo run             # compile + run
cargo run -- args     # run with command-line arguments
cargo test            # run tests
cargo check           # fast "does it compile?" without producing binary
```

## Modules & `mod`

`mod` = how you link `.rs` files into one program + a namespace (paths). 
**Core rule:** modules are NOT auto-discovered. Every level must be declared by its parent, and the chain must be `pub` all the way up or the caller can't see it.

- `mod db;` in main → "load src/db.rs"
- call it via the path: `db::init_pool(...)`
- paths mirror folder structure: `models::db::user::User` = folders + file + symbol
- `pub` = visible outside its module (default is private)

---

### Example 1 — SIMPLE (flat files, one module)

```
src/
  main.rs
  db.rs
```

`src/main.rs`:
```rust
mod db;                        // link db.rs into the program
use db::{create_user, User};   // import, so you can use short names

fn main() {
    let u = User { id: 1, email: "a@b.c".to_string() };
    create_user(&u);
}
```

`src/db.rs`:
```rust
pub struct User { pub id: i64, pub email: String }   // pub = visible to main.rs

pub fn create_user(u: &User) {
    println!("inserting {}", u.email);
}
```

---

### Example 2 — COMPLICATED (nested folders)

```
src/
  main.rs
  models.rs          <-- declares db
  models/
    db.rs            <-- declares user
    db/
      user.rs        <-- the actual code
```

`src/models.rs`:
```rust
pub mod db;   // models/ folder contains a db module
```

`src/models/db.rs`:
```rust
pub mod user;   // db/ folder contains a user module
```

`src/models/db/user.rs`:
```rust
pub struct User { pub id: i64, pub email: String }

impl User {
    pub fn label(&self) -> String { self.email.clone() }
}

pub fn create_user(u: &User) {
    println!("inserting {}", u.email);
}
```

`src/main.rs`:
```rust
mod models;                             // declare the TOP module
use models::db::user::User;             // full path = models::db::user::User
use models::db::user::create_user;      // or your own function

fn main() {
    let u = User { id: 1, email: "a@b.c".to_string() };
    println!("{}", u.label());
    create_user(&u);
}
```

**Why the messy one errors if you forget a `pub`:** drop `pub` from `mod user;` and `main.rs` hits *"module `user` is private"*. Every hop from main down to your type must be `pub`.

> **Old vs new style:** the above shows the *modern* way (a `models.rs` file beside the `models/` folder). The older style uses `models/mod.rs` instead — same idea, same `pub mod` lines, just a differently-named file. Pick one and be consistent.

---

### Example 3 — LEVEL 49 (real backend module architecture)

This is what a serious project actually looks like: nested folders, a **facade** that hides deep paths, a **prelude** for one-line imports, generic types crossing module boundaries, `crate::` vs `super::` paths, and inline `#[cfg(test)]` test modules. Read the file tree first, then each file.

```
src/
  main.rs                 <- crate root: declares the top-level modules
  config.rs               <- flat single-file module
  middleware.rs           <- flat single-file module
  domain/                 <- folder module (mod.rs style)
    mod.rs                <- declares submodules + FACADE re-exports + PRELUDE
    error.rs
    model.rs
    repo.rs               <- has an inline #[cfg(test)] tests module
    service.rs            <- the business logic, uses super:: imports
  http/                   <- folder module
    mod.rs
    routes/               <- nested folder!
      mod.rs              <- uses the super::super:: climb to reach crate root
      auth.rs             <- uses crate:: + prelude (the CLEAN way)
      health.rs
```

**`src/main.rs`** — the crate root. Only sees facades, never deep paths:
```rust
mod config;
mod domain;
mod http;
mod middleware;

fn main() {
    // Deep path fully reachable, but you'd normally use the facade instead.
    let _ = http::routes::auth::signup;
    println!("{} booting", config::APP_NAME);
}
```

**`src/config.rs`** — a flat module. Nothing deep here:
```rust
pub static APP_NAME: &str = "authapi";
pub fn secret() -> [u8; 32] { *b"01234567890123456789012345678901" }
```

**`src/middleware.rs`**:
```rust
pub fn check_auth(token: &str) -> bool {
    token.starts_with("ey") // fake JWT check
}
```

**`src/domain/error.rs`**:
```rust
pub enum Error {
    NotFound,
    Conflict,
    InvalidCredentials,
    Database(String),
}
```

**`src/domain/model.rs`**:
```rust
pub struct User {
    pub id: i64,          // pub fields = read from outside the module
    pub email: String,
    pub password_hash: String,
}

pub struct Claims {
    pub sub: i64,
    pub exp: usize,
}
```

**`src/domain/repo.rs`** — has an inline test module + a generic trait:
```rust
use super::error::Error;      // super:: = climb UP one level (error.rs is a sibling)
use super::model::User;

// A trait = an interface other impls can provide.
pub trait UserRepo {
    async fn find_by_email(&self, email: &str) -> Result<Option<User>, Error>;
    async fn insert(&self, u: User) -> Result<i64, Error>;
}

pub struct SqlUserRepo { pub pool: String }   // fake SQL impl

impl UserRepo for SqlUserRepo {
    async fn find_by_email(&self, _email: &str) -> Result<Option<User>, Error> { Ok(None) }
    async fn insert(&self, _u: User) -> Result<i64, Error> { Ok(1) }
}

// Inline test module — #![cfg(test)] means "only compiled when running cargo test".
#[cfg(test)]
mod tests {
    use super::*;             // brings all of repo.rs into the test scope
    #[test]
    fn can_construct_repo() {
        let _repo = SqlUserRepo { pool: ":memory:".to_string() };
        assert!(true);        // just proves construction works
    }
}
```

**`src/domain/service.rs`** — generic over the repo, uses `super::`:
```rust
use super::error::Error;
use super::model::User;
use super::repo::{SqlUserRepo, UserRepo};

// A project-local alias so functions return DomainResult instead of Result<_, Error>.
pub type DomainResult<T> = std::result::Result<T, Error>;

// Generic: AuthService works with ANY type that implements UserRepo.
pub struct AuthService<R: UserRepo> {
    pub repo: R,
}

impl<R: UserRepo> AuthService<R> {
    pub fn new(repo: R) -> Self { Self { repo } }

    pub async fn signup(&self, email: &str, password: &str) -> DomainResult<User> {
        if self.repo.find_by_email(email).await?.is_some() {
            return Err(Error::Conflict);
        }
        let id = self.repo
            .insert(User { id: 0, email: email.to_string(), password_hash: password.to_string() })
            .await?;
        Ok(User { id, email: email.to_string(), password_hash: String::new() })
    }
}
```

**`src/domain/mod.rs`** — the FACADE + PRELUDE (this is where "level 49" pays off):
```rust
pub mod error;
pub mod model;
pub mod repo;
pub mod service;

// FACADE: re-export the public surface so the REST of the app uses SHALLOW paths.
// Outside world writes `domain::AuthService`, not `domain::service::AuthService<R>`.
pub use error::Error;
pub use model::{Claims, User};
pub use repo::{SqlUserRepo, UserRepo};
pub use service::{AuthService, DomainResult};

// PRELUDE: one wildcard import gives consumers every common symbol at once.
pub mod prelude {
    pub use super::{AuthService, DomainResult, Error, SqlUserRepo, User, UserRepo};
}
```

**`src/http/routes/auth.rs`** — the CLEAN way to reach deep code: `crate::` + prelude:
```rust
// Absolute path + prelude = no guessing, no climbing.
use crate::domain::prelude::*;

pub async fn signup(email: &str, password: &str, svc: &AuthService<SqlUserRepo>) -> DomainResult<()> {
    svc.signup(email, password).await.map(|_| ())
}
```

**`src/http/routes/mod.rs`** — the NIGHTMARE path (`super::super::`):
```rust
pub mod auth;
pub mod health;

// super from here = http ; super::super = crate root.
// So this line == `use crate::middleware::check_auth;`.
use super::super::middleware::check_auth;

pub fn guarded(token: &str) -> bool { check_auth(token) }
```

**`src/http/routes/health.rs`** and **`src/http/mod.rs`**:
```rust
// health.rs
pub fn ping() -> &'static str { "pong" }
```
```rust
// http/mod.rs
pub mod routes;
```

**`src/http/mod.rs`** is just `pub mod routes;` — the folder declares its one child.

---

**What "level 49" actually taught you (the checklist):**

| Trick | Where | What it does |
|---|---|---|
| Facade re-export | `domain/mod.rs` | `pub use service::AuthService;` → consumers use shallow `domain::AuthService` |
| Prelude | `domain/prelude.rs-` | One `use crate::domain::prelude::*;` grabs the whole public surface |
| `super::` | `repo.rs`, `service.rs` | "climb one level up" — import siblings of the folder |
| `crate::` | `routes/auth.rs` | "from the crate root" — absolute, no climbing |
| `super::super::` | `routes/mod.rs` | Deep relative climb (works, but `crate::` is cleaner) |
| Generic crossing modules | `AuthService<R: UserRepo>` | One type shared across `service.rs`, `mod.rs`, `auth.rs` |
| Type alias | `DomainResult<T>` | Shortens every `Result<_, Error>` |
| Inline tests | `repo.rs` `#[cfg(test)]` | Tests live next to the code, use `super::*` |
| Privacy | everywhere | Everything you touch from another module must be `pub` |

**The golden rule this example drills in:** *prefer `crate::` absolute paths* — they never break when you move a file, while `super::super::` chains do. The `super::super::` version is shown so you recognize it when you see it (and know why people avoid it). Facades + preludes are how big Rust projects keep the `use` lines at the top of every file short and the architecture obvious.

---

## The compiler is your teacher

```bash
cargo check   # fastest feedback loop while writing — use it constantly
```

Read errors from the bottom up — the last line is usually the real problem.

---

*Back to [[Rust DB & Auth Guide]]*
