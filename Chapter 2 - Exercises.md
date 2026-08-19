# Chapter 2 — Exercises

## 1. Trace the flow (no code, but critical)

For each of these requests, write down the **status code** you'd expect and **why**:

- `POST /signup` with a valid new email → ?
- `POST /signup` with an email that already exists → ?
- `POST /login` with correct credentials → ?
- `POST /login` with wrong password → ?
- `GET /me` with no `Authorization` header → ?
- `GET /me` with a token that's been tampered with (change one character) → ?
- `GET /me` with a valid token → ?

Now run each against your server and confirm. For the tampered-token test, take a valid token, flip one character, and watch it fail — that's JWT signature verification doing its job.

## 2. Extend the `users` table

Add a `full_name TEXT` column to the schema and to the `User` struct. Make `SignupRequest` accept a `full_name`, insert it, and return it in `AuthResponse`. Rebuild (`cargo run`) and test.

> This forces you to touch **all four layers** (schema, DB function, model, handler) — the exact skill you need for any real backend mutation.

## 3. Write it from memory

Without looking at the files, write the three core `auth.rs` functions from scratch:

```rust
fn hash_password(...) -> ...
fn verify_password(...) -> ...
fn create_token(...) -> ...
```

If you can produce all three with only the crate names as hints, the security section is yours.

## 4. The "one generic 401" principle

In `login`, we return the *same* "invalid email or password" message whether the email doesn't exist **or** the password is wrong. Explain in 2 sentences why this is better than saying "email not found" vs "wrong password". (Hint: what could an attacker learn?)

## 5. (Challenge) A logout

Implement `POST /logout` for real:
- Create a `blacklisted_tokens` table storing token strings + their expiry.
- On `/logout`, decode the JWT, add its unique string (plus `exp`) to the blacklist, return 204.
- In `require_auth`, look up the token in the blacklist and reject ("token revoked") if present.

**Hint:** JWTs here are signed with the same secret but *not encrypted*, so you can read `claims.exp` by decoding without verifying — or just store the blacklist entry with a timestamp and clean it up later.

---

*Back to [[Chapter 2 - Auth with Live DB]] | Syntax reference → [[Cheat Sheet]]*
