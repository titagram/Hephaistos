> Laravel Rust 0.1.4 · `laravel::redis::set` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.set.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#44)

[laravel](../index.md)::[redis](index.md)

# Function set 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#44)

``` rust
pub async fn set<K, V>(key: K, value: V) -> Result<(), Error>where
    K: ToSingleRedisArg + Send + Sync,
    V: ToSingleRedisArg + Send + Sync,
```

Set `key` to `value` on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
