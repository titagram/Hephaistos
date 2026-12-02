> Laravel Rust 0.1.4 · `laravel::redis::exists` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.exists.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#111)

[laravel](../index.md)::[redis](index.md)

# Function exists 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#111)

``` rust
pub async fn exists<K>(key: K) -> Result<bool, Error>where
    K: ToRedisArgs + Send + Sync,
```

Return whether one or more keys exist on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
