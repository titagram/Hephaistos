> Laravel Rust 0.1.4 · `laravel::redis::lpush` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.lpush.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#268)

[laravel](../index.md)::[redis](index.md)

# Function lpush 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#268)

``` rust
pub async fn lpush<K, V>(key: K, value: V) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    V: ToRedisArgs + Send + Sync,
```

Prepend one or more values to the list at `key` on the default Redis connection, and return the list’s new length.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
