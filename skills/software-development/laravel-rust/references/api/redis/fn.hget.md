> Laravel Rust 0.1.4 · `laravel::redis::hget` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.hget.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#198)

[laravel](../index.md)::[redis](index.md)

# Function hget 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#198)

``` rust
pub async fn hget<K, F>(key: K, field: F) -> Result<Option<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
    F: ToSingleRedisArg + Send + Sync,
```

Get the value of `field` in the hash at `key` on the default Redis connection, or `None` when the field is missing.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
