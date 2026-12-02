> Laravel Rust 0.1.4 · `laravel::redis::get` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.get.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#30)

[laravel](../index.md)::[redis](index.md)

# Function get 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#30)

``` rust
pub async fn get<K>(key: K) -> Result<Option<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Get the string value of `key` on the default Redis connection, or `None` when the key doesn’t exist.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
