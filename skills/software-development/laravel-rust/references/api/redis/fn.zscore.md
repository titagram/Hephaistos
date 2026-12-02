> Laravel Rust 0.1.4 · `laravel::redis::zscore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.zscore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#476)

[laravel](../index.md)::[redis](index.md)

# Function zscore 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#476)

``` rust
pub async fn zscore<K, M>(key: K, member: M) -> Result<Option<f64>, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToSingleRedisArg + Send + Sync,
```

Return the score of `member` in the sorted set at `key` on the default Redis connection, or `None` when the member is missing.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
