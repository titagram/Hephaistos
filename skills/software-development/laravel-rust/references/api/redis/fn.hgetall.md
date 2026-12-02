> Laravel Rust 0.1.4 · `laravel::redis::hgetall` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.hgetall.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#253)

[laravel](../index.md)::[redis](index.md)

# Function hgetall 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#253)

``` rust
pub async fn hgetall<K>(key: K) -> Result<HashMap<String, String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Get all fields and values in the hash at `key` on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
