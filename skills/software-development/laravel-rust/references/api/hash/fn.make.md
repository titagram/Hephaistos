> Laravel Rust 0.1.4 · `laravel::hash::make` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/fn.make.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#58)

[laravel](../index.md)::[hash](index.md)

# Function make 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#58)

``` rust
pub async fn make(password: impl AsRef<str>) -> Result<PasswordHash, Error>
```

Hashes a password with the configured rounds and returns the `$2y$` hash to store.

The hashing runs on Tokio’s blocking pool.

``` rust
let hash = laravel::hash::make("correct horse battery staple").await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `422` [`PasswordTooLong`](struct.PasswordTooLong.md "struct laravel::hash::PasswordTooLong") error when the password is longer than [`MAX_PASSWORD_BYTES`](constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"), because bcrypt would otherwise cut it short. Fails with a `500` when hashing can’t run.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application, as described for [`Context`](../context/struct.Context.md "struct laravel::context::Context"), and without a Tokio runtime.
