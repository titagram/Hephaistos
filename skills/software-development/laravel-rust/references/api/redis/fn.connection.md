> Laravel Rust 0.1.4 · `laravel::redis::connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#181)

[laravel](../index.md)::[redis](index.md)

# Function connection 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#181)

``` rust
pub fn connection(name: &str) -> Result<Connection, Error>
```

Get a connection by name, without opening it. See [`RedisManager::connection`](struct.RedisManager.md#method.connection "method laravel::redis::RedisManager::connection").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the name isn’t defined, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
