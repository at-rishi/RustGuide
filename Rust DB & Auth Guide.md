# Rust DB & Auth Guide 🦀

> **Goal:** Go from "I know nothing about Rust" → a working Rust backend that connects to a live database, with real signup + login.
> **Stack (one opinionated choice + why):** `axum` (HTTP framework) + `sqlx` (async DB layer) + SQLite for instant first-run, then swap to PostgreSQL (you already run PG locally). `argon2` for password hashing, JWT for sessions.

---

## How to use this vault

Read the chapters **in order**. Each one builds on the last. Every chapter ends with a **project** you actually run, plus **exercises**.

- [[Chapter 1 - Rust Fundamentals]] — the *minimum* Rust concepts you need. Skip nothing here; it's short on purpose.
- [[Chapter 1 - DB Connection Project]] — connect Rust to a real database and run CRUD. **This is the deliverable of step 1.**
- [[Chapter 1 - Exercises]] — practice questions to lock it in.
- [[Chapter 2 - Auth with Live DB]] — full signup + login against the live DB: hashing, tokens, protected routes.
- [[Chapter 2 - Exercises]] — practice for auth.
- [[Cheat Sheet]] — the handful of Rust syntax bits you'll reach for constantly.

---

## The game plan (30-second version)

```
Phase 0: Install Rust (5 min)
   ↓
Chapter 1: learn just enough Rust + connect a DB, run CRUD  ← YOU ARE HERE
   ↓
Chapter 2: add signup/login/auth on top of that same DB
```

**Time estimate:** a committed weekend gets you through Chapter 1; Chapter 2 is another day or two. The fundamentals chapter is intentionally short — you don't need to "learn Rust" first, you need to learn *just enough* to run a DB and an HTTP server, then learn the rest as you hit it.

---

## The single most important mental model

> Rust makes you write **correct code at compile time**. It won't let you compile bugs (use-after-free, data races, null access) that C/JS/Python would let through. That "fighting the compiler" feeling is the compiler *teaching* you to be correct — it gets dramatically easier after the first couple days.

Don't fight it. When the compiler complains, read the error, understand what invariant it's protecting, and fix it properly.

---

## Prerequisites on this machine

- You already have a local PostgreSQL (memory: `hitesh_db_001` on `localhost:5432`). We'll use SQLite first (zero config) then point at PG.
- [[rustup]] and `cargo` are the install step — see [[Chapter 1 - Rust Fundamentals#Phase 0 - Install Rust]].

---

*Next → [[Chapter 1 - Rust Fundamentals]]*
