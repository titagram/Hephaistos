> Laravel Rust 0.1.4 · `laravel::redis::hset` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.hset.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#216)

[laravel](../index.md)::[redis](index.md)

# Function hset 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#216)

``` rust
pub async fn hset<K, F, V>(key: K, field: F, value: V) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    F: ToSingleRedisArg + Send + Sync,
    V: ToSingleRedisArg + Send + Sync,
```

Set `field` to `value` in the hash at `key` on the default Redis connection, and return how many new fields were added.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
