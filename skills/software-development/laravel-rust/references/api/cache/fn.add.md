> Laravel Rust 0.1.4 · `laravel::cache::add` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.add.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#428)

[laravel](../index.md)::[cache](index.md)

# Function add 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#428)

``` rust
pub async fn add(
    key: &str,
    value: impl Serialize,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<bool, Error>
```

Store a value in the default store when the key has none. See [`Repository::add`](struct.Repository.md#method.add "method laravel::cache::Repository::add").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the value can’t be serialized, or when the store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
