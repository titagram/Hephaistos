> Laravel Rust 0.1.4 · `laravel::redis::smembers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.smembers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#388)

[laravel](../index.md)::[redis](index.md)

# Function smembers 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#388)

``` rust
pub async fn smembers<K>(key: K) -> Result<HashSet<String>, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Return all members of the set at `key` on the default Redis connection.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
