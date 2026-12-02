> Laravel Rust 0.1.4 · `laravel::redis::lrange` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.lrange.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#330)

[laravel](../index.md)::[redis](index.md)

# Function lrange 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#330)

``` rust
pub async fn lrange<K>(
    key: K,
    start: isize,
    stop: isize,
) -> Result<Vec<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Get the elements of the list at `key` from `start` through `stop` on the default Redis connection. Negative indexes count from the end of the list.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
