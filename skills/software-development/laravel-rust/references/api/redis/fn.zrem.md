> Laravel Rust 0.1.4 · `laravel::redis::zrem` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.zrem.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#443)

[laravel](../index.md)::[redis](index.md)

# Function zrem 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#443)

``` rust
pub async fn zrem<K, M>(key: K, members: M) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToRedisArgs + Send + Sync,
```

Remove one or more members from the sorted set at `key` on the default Redis connection, and return how many were removed.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
