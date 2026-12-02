> Laravel Rust 0.1.4 · `laravel::cache::put` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.put.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#399)

[laravel](../index.md)::[cache](index.md)

# Function put 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#399)

``` rust
pub async fn put(
    key: &str,
    value: impl Serialize,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<(), Error>
```

Store a value in the default store for `ttl`. See [`Repository::put`](struct.Repository.md#method.put "method laravel::cache::Repository::put").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the value can’t be serialized, or when the store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
