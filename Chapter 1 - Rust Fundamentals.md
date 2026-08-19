# Chapter 1 — Rust Fundamentals

Everything here is the **minimum** you need before you can connect a database. It's deliberately short. You will *not* need macros, deep lifetimes, or advanced traits yet — I'll flag what to skip so you don't drown.

---

## Phase 0 — Install Rust (5 min)

Open a terminal (git-bash works fine on Windows) and run:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Then **close and reopen your terminal**, and verify:

```bash
rustc --version   # the compiler
cargo --version   # the build tool + package manager (like npm + pip in one)
```

**`cargo` is how you'll do everything**: `cargo new`, `cargo run`, `cargo build`, `cargo add`, `cargo test`.

Create your first project:

```bash
cargo new rust_playground
cd rust_playground
cargo run
```

You'll see `Hello, world!` printed. Open `src/main.rs` and change it to whatever you want, then `cargo run` again.

---

## Concept 1 — The one big idea: Ownership (5 minutes)

This is the thing that makes Rust special and it's the first wall everyone hits. Here's the whole idea:

- Every value has **exactly one owner**.
- When the owner goes out of scope, the value is **dropped** (freed from memory).
- You can **move** a value to a new owner, or **borrow** a reference to it.
- There's no garbage collector running in the background. Ownership is checked *at compile time*, so it costs zero runtime.

```rust
fn main() {
    let name = String::from("hello");   // 'name' owns the string
    let other = name;                    // ownership MOVES to 'other'
    // println!("{name}");               // ❌ ERROR: name no longer owns it (moved)
    println!("{other}");                 // ✅ fine
}
```

**Borrowing (the fix):** pass by reference with `&`, so the value isn't moved:

```rust
fn print_it(s: &String) {
    println!("{s}");
}

fn main() {
    let name = String::from("hello");
    print_it(&name);   // borrows, doesn't move
    println!("{name}"); // ✅ still usable
}
```

> **Don't memorize the rule — just remember this:** *if you pass a value somewhere and then the compiler yells "value moved here / borrowed here", throw a `&` on it.* That's 90% of ownership errors fixed.

**Two more rules you'll trip on:**
- One value can have ONE mutable borrow (`&mut`) OR many immutable borrows (`&`), not both at once.
- This prevents data races at compile time. You'll rarely fight this while connecting a DB; just know it exists.

---

## Concept 2 — Result & `?` (error handling)

Functions that can fail return a `Result<T, E>` — either `Ok(value)` or `Err(error)`. You handle it with `match` or, more commonly, the `?` operator which says *"if this errors, return the error up immediately"*:

```rust
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err("division by zero".to_string())
    } else {
        Ok(a / b)
    }
}

fn main() -> Result<(), String> {
    let result = divide(10.0, 2.0)?;  // if Err, main returns early with the error
    println!("{result}");             // 5
    Ok(())
}
```

**You'll write `?` constantly** with databases and file/network I/O. Nearly every `sqlx` call returns a `Result` you'll chain `?` on.

---

## Concept 3 — `async` / `await` (because DBs are slow)

A database call takes milliseconds, and while waiting you don't want to block the whole server. `async fn` marks a function as non-blocking; `await` pauses until its value is ready.

```rust
use tokio::time::{sleep, Duration};

async fn fetch_user() -> String {
    sleep(Duration::from_millis(50)).await; // pretend DB lookup
    String::from("alice")
}

#[tokio::main] // <- the runtime that powers async. Put this on main.
async fn main() {
    let user = fetch_user().await;
    println!("{user}");
}
```

**You do NOT need to understand how async works under the hood.** Just know:
- async functions return a "future" that does nothing until you `.await` it.
- `.await` is mandatory — forgetting it is a common beginner bug.
- `#[tokio::main]` on your `main` is the standard way to enable async. (tokio + axum are built on this.)

---

## Concept 4 — Structs, enums, `impl`

`struct` bundles fields (like a class with only data), `impl` adds methods:

```rust
struct User {
    id: i64,
    email: String,
}

impl User {
    fn greeting(&self) -> String {   // &self = "method operating on this instance"
        format!("Hi {}", self.email)
    }
}

fn main() {
    let u = User { id: 1, email: "a@b.c".into() };
    println!("{}", u.greeting());
}
```

`enum` for a value that's one of several options — you'll see this a lot in web args and domain modeling:

```rust
enum Role { Admin, User }
```

With `Option<T>` being the most famous enum: `Some(value)` or `None` (Rust's "nullable" — but checked at compile time):

```rust
fn find(id: i64) -> Option<String> {
    if id == 1 { Some("alice".into()) } else { None }
}

fn main() {
    match find(1) {
        Some(name) => println!("found {name}"),
        None => println!("not found"),
    }
}
```

---

## Concept 5 — `pub`, modules, and the crate

- `pub` = make something visible outside its module (public).
- The binary's entry is `src/main.rs`.
- `main()` is where everything starts.
- You add external libraries ("crates") to `Cargo.toml`. `cargo add sqlx` installs one.

---

## ✅ What you must know before Chapter 1's project

1. `cargo new` / `cargo run` / `cargo add`
2. Passing things with `&` when the compiler complains about moves
3. `Result` + `?`
4. `async fn` + `.await` + `#[tokio::main]`
5. Making a `struct`, using `impl` to add a method

That's genuinely it for now. Don't go read "The Book" start to finish — come back to it when you *need* a concept.

## ❌ What you do NOT need yet (ignore these until you hit them)

| Concept | Why skip now |
|---|---|
| Deep lifetimes (`'a`, `'static` everywhere) | Encounter `'static` in a few crate signatures; you don't need to write your own lifetimes yet |
| Advanced traits / generics (`Box<dyn Trait>`) | You'll meet `dyn` in middleware; fine to treat as magic at first |
| Macros (`macro_rules!`) | You'll use `derive` macros (`#[derive(Serialize)]`) as decoration; you don't write your own |
| Smart pointers (`Rc`, `Arc`, `Mutex`) | `Arc` + `Mutex` may appear in shared-state; we avoid needing them early |
| `unsafe` | Never needed for this guide |

Skip list lets you *finish* instead of drowning. Revisit later.

---

*Next → [[Chapter 1 - DB Connection Project]]. When ready, test yourself with [[Chapter 1 - Exercises]].*
