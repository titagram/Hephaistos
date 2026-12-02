> Laravel Rust 0.1.4 · `laravel::rate_limit::clear` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/fn.clear.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#239)

[laravel](../index.md)::[rate_limit](index.md)

# Function clear 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#239)

``` rust
pub async fn clear(key: &str) -> Result<(), Error>
```

Forget the key’s attempts, such as after a successful login.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the cache store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
