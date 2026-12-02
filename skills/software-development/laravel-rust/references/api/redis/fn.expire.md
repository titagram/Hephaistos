> Laravel Rust 0.1.4 · `laravel::redis::expire` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.expire.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#128)

[laravel](../index.md)::[redis](index.md)

# Function expire 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#128)

``` rust
pub async fn expire<K>(
    key: K,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<bool, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Make `key` expire after `ttl` (such as `5.minutes()`) on the default Redis connection, and return `true` when the key exists.

Sub-second positive durations round up to one second to match Redis’s `EXPIRE` granularity.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
