> Laravel Rust 0.1.4 · `laravel::redis::zadd` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.zadd.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#420)

[laravel](../index.md)::[redis](index.md)

# Function zadd 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#420)

``` rust
pub async fn zadd<K, M, S>(key: K, member: M, score: S) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToSingleRedisArg + Send + Sync,
    S: ToSingleRedisArg + Send + Sync,
```

Add `member` with `score` to the sorted set at `key` on the default Redis connection, or update the score of an existing member, and return how many new members were added.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
