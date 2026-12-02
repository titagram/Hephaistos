> Laravel Rust 0.1.4 · `laravel::redis::llen` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.llen.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#344)

[laravel](../index.md)::[redis](index.md)

# Function llen 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#344)

``` rust
pub async fn llen<K>(key: K) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Return the length of the list at `key` on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
