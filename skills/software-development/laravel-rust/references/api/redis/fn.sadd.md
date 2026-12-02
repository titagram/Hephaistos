> Laravel Rust 0.1.4 · `laravel::redis::sadd` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.sadd.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#359)

[laravel](../index.md)::[redis](index.md)

# Function sadd 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#359)

``` rust
pub async fn sadd<K, M>(key: K, member: M) -> Result<usize, Error>where
    K: ToSingleRedisArg + Send + Sync,
    M: ToRedisArgs + Send + Sync,
```

Add one or more members to the set at `key` on the default Redis connection, and return how many new members were added.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
