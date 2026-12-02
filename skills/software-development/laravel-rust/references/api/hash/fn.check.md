> Laravel Rust 0.1.4 · `laravel::hash::check` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/fn.check.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#90)

[laravel](../index.md)::[hash](index.md)

# Function check 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#90)

``` rust
pub async fn check(password: impl AsRef<str>, hash: impl AsRef<str>) -> bool
```

Returns whether a password matches a stored hash.

The check runs on Tokio’s blocking pool. An empty hash, a malformed hash, or a hash from another algorithm never matches. Bcrypt uses only the first [`MAX_PASSWORD_BYTES`](constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES") of a password, so `check` compares only those bytes of a longer password. Hashes that other applications made from long passwords still verify.

``` rust
if laravel::hash::check("correct horse battery staple", &stored).await {
    // Log the user in...
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics without a Tokio runtime.
