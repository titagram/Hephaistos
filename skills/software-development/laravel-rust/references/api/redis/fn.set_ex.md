> Laravel Rust 0.1.4 · `laravel::redis::set_ex` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.set_ex.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#61)

[laravel](../index.md)::[redis](index.md)

# Function set_ex 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#61)

``` rust
pub async fn set_ex<K, V>(
    key: K,
    value: V,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<(), Error>where
    K: ToSingleRedisArg + Send + Sync,
    V: ToSingleRedisArg + Send + Sync,
```

Set `key` to `value` on the default Redis connection, expiring after `ttl` (such as `5.minutes()`).

Sub-second positive durations round up to one second to match Redis’s `SETEX` granularity.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
