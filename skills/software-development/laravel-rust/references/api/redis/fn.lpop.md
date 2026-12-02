> Laravel Rust 0.1.4 · `laravel::redis::lpop` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.lpop.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#298)

[laravel](../index.md)::[redis](index.md)

# Function lpop 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#298)

``` rust
pub async fn lpop<K>(key: K) -> Result<Option<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Remove and return the first element of the list at `key` on the default Redis connection, or `None` when the list is empty.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
