> Laravel Rust 0.1.4 · `laravel::redis::srem` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.srem.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#374)

[laravel](../index.md)::[redis](index.md)

# Function srem 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#374)

``` rust
pub async fn srem<K, M>(key: K, member: M) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToRedisArgs + Send + Sync,
```

Remove one or more members from the set at `key` on the default Redis connection, and return how many were removed.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
