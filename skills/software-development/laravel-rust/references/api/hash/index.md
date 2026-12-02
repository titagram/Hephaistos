> Laravel Rust 0.1.4 · `laravel::hash` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/hash.rs#1)

[laravel](../index.md)

# Module hash 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/hash.rs#1)

Password hashing with bcrypt.

Store a hash of each user’s password, never the password itself. [`make`](fn.make.md "fn laravel::hash::make") hashes a password with the configured [rounds](../config/hashing/struct.Hashing.md#structfield.rounds "field laravel::config::hashing::Hashing::rounds"), [`check`](fn.check.md "fn laravel::hash::check") verifies a password against a stored hash, and [`needs_rehash`](fn.needs_rehash.md "fn laravel::hash::needs_rehash") says when to replace a stored hash. Bcrypt is slow on purpose, so `make` and `check` run it on Tokio’s blocking pool, and the runtime’s worker threads keep serving other requests.

``` rust
let hash = laravel::hash::make("correct horse battery staple").await?;

assert!(laravel::hash::check("correct horse battery staple", &hash).await);
assert!(!laravel::hash::check("wrong password", &hash).await);
```

Hashes use bcrypt’s `$2y$` format, and `check` also verifies `$2a$` and `$2b$` hashes. To learn more, check out the [hashing guide](../../manual/hashing.md).

<a id="structs"></a>

## Structs

[Password](struct.Password.md)  
A plain-text password from a form, such as a login or sign-up form’s `password` field.

[PasswordHash](struct.PasswordHash.md)  
A stored password hash, such as the value of a user’s `password` column.

[PasswordTooLong](struct.PasswordTooLong.md)  
The error for a password longer than [`MAX_PASSWORD_BYTES`](constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"), which [`make`](fn.make.md "fn laravel::hash::make") refuses to hash.

<a id="constants"></a>

## Constants

[MAX_PASSWORD_BYTES](constant.MAX_PASSWORD_BYTES.md)  
The most bytes of a password bcrypt uses.

<a id="functions"></a>

## Functions

[check](fn.check.md)  
Returns whether a password matches a stored hash.

[make](fn.make.md)  
Hashes a password with the configured rounds and returns the `$2y$` hash to store.

[needs_rehash](fn.needs_rehash.md)  
Returns whether a stored hash should be replaced.
