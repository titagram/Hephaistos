> Laravel Rust 0.1.4 · `laravel::redis::sismember` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.sismember.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#402)

[laravel](../index.md)::[redis](index.md)

# Function sismember 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#402)

``` rust
pub async fn sismember<K, M>(key: K, member: M) -> Result<bool, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToSingleRedisArg + Send + Sync,
```

Return whether `member` belongs to the set at `key` on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
