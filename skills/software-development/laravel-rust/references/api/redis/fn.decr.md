> Laravel Rust 0.1.4 · `laravel::redis::decr` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.decr.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#180)

[laravel](../index.md)::[redis](index.md)

# Function decr 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#180)

``` rust
pub async fn decr<K, V>(key: K, delta: V) -> Result<isize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    V: ToSingleRedisArg + Send + Sync,
```

Decrement the integer stored at `key` by `delta` on the default Redis connection and return the new value.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
