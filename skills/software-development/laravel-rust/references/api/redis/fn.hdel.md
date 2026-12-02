> Laravel Rust 0.1.4 · `laravel::redis::hdel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.hdel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#239)

[laravel](../index.md)::[redis](index.md)

# Function hdel 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#239)

``` rust
pub async fn hdel<K, F>(key: K, field: F) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    F: ToRedisArgs + Send + Sync,
```

Remove one or more fields from the hash at `key` on the default Redis connection, and return how many were removed.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
