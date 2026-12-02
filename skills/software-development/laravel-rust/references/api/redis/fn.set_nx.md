> Laravel Rust 0.1.4 · `laravel::redis::set_nx` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.set_nx.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#80)

[laravel](../index.md)::[redis](index.md)

# Function set_nx 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#80)

``` rust
pub async fn set_nx<K, V>(key: K, value: V) -> Result<bool, Error>where
    K: ToSingleRedisArg + Send + Sync,
    V: ToSingleRedisArg + Send + Sync,
```

Set `key` to `value` on the default Redis connection only if `key` doesn’t already exist. Returns `true` when the key was set.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
