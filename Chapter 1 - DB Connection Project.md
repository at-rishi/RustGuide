# Chapter 1 — DB Connection Project

> **The deliverable of step 1.** By the end you'll have a real Rust program that connects to a real database, creates tables, and does full CRUD (create/read/update/delete) — and you'll understand why this exact stack.

## The stack & why

| Piece | Choice | Why |
|---|---|---|
| Async runtime | `tokio` | The de-facto standard; axum is built on it |
| DB access | `sqlx` | Async, works with SQLite + PostgreSQL + MySQL, ships built-in migrating, and can **type-check your SQL at compile time** |
| DB for now | SQLite | Zero setup, one file, runs instantly — perfect while learning |
| Later | PostgreSQL | You already run PG locally; swap is ~5 lines (section at the bottom) |

**Why `sqlx` and not `diesel`?** Both are fine. `sqlx` is more beginner-friendly because it's async-first (matches axum), does migrations with plain `.sql` files (easy to read), and doesn't force an ORM's mapping layer on you — you can write normal SQL. Diesel is more "ORM-like" (like an Hibernate/EF for Rust) but has a steeper setup with its CLI and type-mapping concepts. For learning + a JSON API backend, `sqlx` is the smoother path. Honest trade-off: Diesel gives you compile-time schema safety more strictly; sqlx gives you a gentler ramp and less magic.

---

## 1. Create the project

```bash
cargo new rustdb
cd rustdb
```

## 2. Add dependencies

```bash
cargo add tokio --features full
cargo add sqlx --features runtime-tokio,sqlite,macros,migrate
cargo add serde --features derive
cargo add serde_json
```

Your `Cargo.toml` `[dependencies]` should look close to:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
sqlx = { version = "0.8", features = ["runtime-tokio", "sqlite", "macros", "migrate"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

> **The `features` flags matter.** `runtime-tokio` makes sqlx work with the tokio async runtime; `sqlite` enables SQLite support; `macros` + `migrate` let us use the migration helpers later. This is how Rust crates stay lean — you opt in to what you need.

## 3. Connect and create a table (the "hello world" of DBs)

Replace `src/main.rs`:

```rust
use sqlx::sqlite::{SqlitePool, SqlitePoolOptions};

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    // 1. A connection POOL (multiple connections, reused) — not a single connection.
    let pool = SqlitePoolOptions::new()
        .max_connections(5)
        .connect("sqlite:app.db")   // SQLite = one file named app.db, created on demand
        .await?;

    println!("✅ Connected to the database");

    // 2. Create a table if it doesn't exist. Plain SQL — no magic.
    sqlx::query(
        "CREATE TABLE IF NOT EXISTS users (
            id         INTEGER PRIMARY KEY AUTOINCREMENT,
            email      TEXT    NOT NULL UNIQUE,
            name       TEXT    NOT NULL,
            created_at TEXT    NOT NULL DEFAULT (datetime('now'))
        )",
    )
    .execute(&pool)
    .await?;

    println!("✅ Table 'users' ready");

    Ok(())
}
```

Run it:

```bash
cargo run
```

You now have a working Rust → database connection and a `users` table. An `app.db` file appeared in your project folder. **Open it** with any SQLite viewer (`sqlite3 app.db .tables` in terminal works, or DB Browser for SQLite) — the table is really there. This is a *live database*, not a mock.

> **Why a pool and not one connection?** A web server handles many concurrent requests; each needs a DB connection. A pool keeps N ready and hands them out — that's how real backends scale past one user at a time. Start with `max_connections(5)`.

---

## 4. Full CRUD — insert, read, update, delete

Extend `main.rs` to do real operations:

```rust
use sqlx::sqlite::{SqlitePool, SqlitePoolOptions};
use sqlx::Row;

#[derive(Debug)]
struct User {
    id: i64,
    email: String,
    name: String,
}

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    let pool = SqlitePoolOptions::new()
        .max_connections(5)
        .connect("sqlite:app.db")
        .await?;

    sqlx::query(
        "CREATE TABLE IF NOT EXISTS users (
            id         INTEGER PRIMARY KEY AUTOINCREMENT,
            email      TEXT    NOT NULL UNIQUE,
            name       TEXT    NOT NULL,
            created_at TEXT    NOT NULL DEFAULT (datetime('now'))
        )",
    )
    .execute(&pool)
    .await?;

    // --- CREATE: use ? placeholders for values (never string-concatenate into SQL!) ---
    let result = sqlx::query("INSERT INTO users (email, name) VALUES (?, ?)")
        .bind("alice@example.com")
        .bind("Alice")
        .execute(&pool)
        .await?;
    println!("✅ Inserted row with id = {}", result.last_insert_rowid());

    // --- READ: fetch a row and map columns into a struct manually ---
    let row = sqlx::query("SELECT id, email, name FROM users WHERE email = ?")
        .bind("alice@example.com")
        .fetch_one(&pool)
        .await?;
    let user = User {
        id: row.get("id"),
        email: row.get("email"),
        name: row.get("name"),
    };
    println!("🔍 Found: {:?}", user);

    // --- UPDATE ---
    sqlx::query("UPDATE users SET name = ? WHERE email = ?")
        .bind("Alice Updated")
        .bind("alice@example.com")
        .execute(&pool)
        .await?;
    println!("✅ Updated name");

    // --- DELETE ---
    sqlx::query("DELETE FROM users WHERE email = ?")
        .bind("alice@example.com")
        .execute(&pool)
        .await?;
    println!("✅ Deleted Alice");

    Ok(())
}
```

Run it again:

```bash
cargo run
```

You'll see insert → read → update → delete all succeed against the live DB.

**Three habits baked in here (carry these forever):**
1. **Never build SQL by string concatenation** (`format!("...{email}")`) — that's how SQL injection happens. Always `?` + `.bind()`.
2. `?` propagates the `Result` — if the DB call fails, the error bubbles up instead of crashing blindly.
3. `.await` on every async call.

---

## 5. The nicer way: `FromRow` (auto-mapping) + typed errors

Manual `.get("col")` is fine but tedious. sqlx can map rows straight into your struct:

```rust
use sqlx::{FromRow, sqlite::SqlitePoolOptions};

#[derive(Debug, FromRow)]   // <- derive: sqlx generates the mapping code for you
struct User {
    id: i64,
    email: String,
    name: String,
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = SqlitePoolOptions::new()
        .max_connections(5)
        .connect("sqlite:app.db")
        .await?;

    // Fetch ALL rows into a Vec<User> automatically:
    let users: Vec<User> = sqlx::query_as::<_, User>(
        "SELECT id, email, name FROM users",
    )
    .fetch_all(&pool)
    .await?;

    for u in &users {
        println!("{:?}", u);
    }

    Ok(())
}
```

Note `Result<(), Box<dyn std::error::Error>>` — a "wrapper" error type that accepts any error. Useful for quick scripts; real apps use a custom error type (we'll reach for one in Chapter 2).

> **`query_as` + `FromRow` is your daily driver** for reads. `query` + `.execute` is your daily driver for writes. Remember those two.

---

## 🔁 Bonus: a tiny command-line app

To make this feel like a real tool, accept the operation + email from the command line:

```rust
use sqlx::{FromRow, sqlite::SqlitePoolOptions};
use std::env;

#[derive(Debug, FromRow)]
struct User { id: i64, email: String, name: String }

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = SqlitePoolOptions::new().max_connections(5).connect("sqlite:app.db").await?;

    let args: Vec<String> = env::args().collect();
    let cmd = args.get(1).map(|s| s.as_str()).unwrap_or("list");

    match cmd {
        "create" => {
            let email = args.get(2).expect("usage: create <email> <name>");
            let name = args.get(3).expect("usage: create <email> <name>");
            sqlx::query("INSERT INTO users (email, name) VALUES (?, ?)")
                .bind(email).bind(name)
                .execute(&pool).await?;
            println!("created {email}");
        }
        "list" => {
            let users: Vec<User> = sqlx::query_as("SELECT id, email, name FROM users")
                .fetch_all(&pool).await?;
            println!("{:#?}", users);
        }
        other => println!("unknown command: {other}"),
    }
    Ok(())
}
```

```bash
cargo run -- create bob@x.com Bob
cargo run -- list
```

---

## 🔧 Switching to your local PostgreSQL

SQLite was for zero-friction learning. When you're ready to hit the real Postgres you already run, it's a small change.

1. Add the feature tag to sqlx:
   ```bash
   cargo add sqlx --features runtime-tokio,postgres,macros,migrate
   ```
2. Change the connection:
   ```rust
   use sqlx::postgres::{PgPool, PgPoolOptions};

   let pool = PgPoolOptions::new()
       .max_connections(5)
       .connect("postgres://postgres:YOUR_PASSWORD@localhost:5432/rustdb")
       .await?;
   ```
3. Change the type names: `SqlitePool` → `PgPool`, `sqlx::QueryBuilder`/query text stays the same SQL for our simple queries, and `?` bindings work identically.
   - Note: Postgres uses `$1, $2` placeholders instead of `?`. sqlx handles the differences; the `.bind()` API is the same.
4. Create the database first: `createdb rustdb` (or via psql).

When you reach **Chapter 2**, pick one DB and stick with it for the auth code — everything works on both.

---

*Done? Test yourself → [[Chapter 1 - Exercises]]. Then move on → [[Chapter 2 - Auth with Live DB]].*
