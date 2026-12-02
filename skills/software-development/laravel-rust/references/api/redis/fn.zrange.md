> Laravel Rust 0.1.4 · `laravel::redis::zrange` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.zrange.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#461)

[laravel](../index.md)::[redis](index.md)

# Function zrange 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#461)

``` rust
pub async fn zrange<K>(
    key: K,
    start: isize,
    stop: isize,
) -> Result<Vec<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Return the members of the sorted set at `key` from rank `start` through rank `stop` on the default Redis connection, ordered by score from lowest to highest.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
