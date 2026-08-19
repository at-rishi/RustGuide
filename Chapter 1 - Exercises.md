# Chapter 1 — Exercises

Answer by **actually writing and running code** — not just reading. The last two are your checkpoints for "am I ready for Chapter 2?"

## 1. Ownership warm-up

```rust
fn main() {
    let s = String::from("hello");
    let t = s;          // what happens to s here?
    println!("{}", s);  // does this compile? why or why not?
}
```

- Predict the compile result, then run it. Fix it by borrowing with `&`. Explain in one sentence why Rust does this.

## 2. Result + `?`

Write a function `parse_age(input: &str) -> Result<u8, String>` that:
- returns `Ok(age)` if the string parses to a number between 0 and 130,
- returns `Err(...)` otherwise.

In `main`, call it with a good and a bad input using `?` (make `main` return a `Result<(), String>`), and print the parsed age.

## 3. Struct + method

Define a `Book { title: String, pages: u32 }` struct with a method `is_long(&self) -> bool` that returns `true` if `pages > 300`. Create two books, print whether each is long.

## 4. Small async + sqlx script

Write a program that:
1. Connects to `sqlite:app.db` (reuse Chapter 1's project).
2. Creates a table `products (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, price REAL NOT NULL)`.
3. Inserts three products.
4. Fetches and prints all of them using `query_as` + `FromRow` + a `Product` struct.

**Checkpoint:** if this runs clean, you own the fundamentals.

## 5. The "no raw string concat" rule

Convert this **dangerous** snippet into the safe `?`/`.bind()` form, and say what attack it prevents:

```rust
// ❌ DON'T do this:
let email = "alice@example.com";
let sql = format!("SELECT * FROM users WHERE email = '{}'", email);
```

## ❗ Final checkpoint — do this before Chapter 2

In Chapter 1's project, refactor so that your DB operations live inside functions like:

```rust
async fn create_user(pool: &SqlitePool, email: &str, name: &str) -> Result<(), sqlx::Error> {
    sqlx::query("INSERT INTO users (email, name) VALUES (?, ?)")
        .bind(email).bind(name)
        .execute(pool).await?;
    Ok(())
}
```

and `main` just calls them:

```rust
#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    let pool = SqlitePoolOptions::new().max_connections(5).connect("sqlite:app.db").await?;
    create_user(&pool, "a@b.c", "Alice").await?;
    list_users(&pool).await?;
    Ok(())
}
```

Why does this matter? **Chapter 2 turns these same functions into HTTP handlers.** If you can already split logic into functions that take `&SqlitePool`, you're 80% of the way to an axum server. Do this refactor *yourself*, then compare with the project file.

---

*Back to [[Chapter 1 - DB Connection Project]] | Onward → [[Chapter 2 - Auth with Live DB]]*
