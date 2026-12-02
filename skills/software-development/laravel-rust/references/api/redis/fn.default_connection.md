> Laravel Rust 0.1.4 · `laravel::redis::default_connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.default_connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#167)

[laravel](../index.md)::[redis](index.md)

# Function default_connection 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#167)

``` rust
pub fn default_connection() -> Result<Connection, Error>
```

Get the default connection, named by `config.redis.default`, without opening it.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
