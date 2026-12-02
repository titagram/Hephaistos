> Laravel Rust 0.1.4 · `laravel::redis::del` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.del.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#97)

[laravel](../index.md)::[redis](index.md)

# Function del 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#97)

``` rust
pub async fn del<K>(key: K) -> Result<usize, Error>where
    K: ToRedisArgs + Send + Sync,
```

Delete one or more keys on the default Redis connection, and return how many were removed.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
