> Laravel Rust 0.1.4 · `laravel::cache::increment_or_add` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.increment_or_add.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#455)

[laravel](../index.md)::[cache](index.md)

# Function increment_or_add 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#455)

``` rust
pub async fn increment_or_add(
    key: &str,
    by: i64,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<i64, Error>
```

Add `by` to an integer value in the default store, or store `by` for `ttl` when the key is missing. See [`Repository::increment_or_add`](struct.Repository.md#method.increment_or_add "method laravel::cache::Repository::increment_or_add").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
