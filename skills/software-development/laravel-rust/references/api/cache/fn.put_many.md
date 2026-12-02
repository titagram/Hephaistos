> Laravel Rust 0.1.4 · `laravel::cache::put_many` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.put_many.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#412)

[laravel](../index.md)::[cache](index.md)

# Function put_many 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#412)

``` rust
pub async fn put_many<K, V>(
    values: impl IntoIterator<Item = (K, V)>,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<(), Error>where
    K: AsRef<str>,
    V: Serialize,
```

Store several values in the default store for `ttl`. See [`Repository::put_many`](struct.Repository.md#method.put_many "method laravel::cache::Repository::put_many").

<a id="errors"></a>

## [§](#errors)Errors

Fails when a value can’t be serialized, or when the store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
