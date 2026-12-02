> Laravel Rust 0.1.4 · `laravel::redis::ttl` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.ttl.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#149)

[laravel](../index.md)::[redis](index.md)

# Function ttl 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/commands.rs#149)

``` rust
pub async fn ttl<K>(key: K) -> Result<IntegerReplyOrNoOp, Error>where
    K: ToSingleRedisArg + Send + Sync,
```

Return the remaining lifetime of `key` in seconds on the default Redis connection.

The [`IntegerReplyOrNoOp`](https://docs.rs/laravel-rust/0.1.4/laravel/redis/client/enum.IntegerReplyOrNoOp.html "enum laravel::redis::client::IntegerReplyOrNoOp") it returns also says when the key doesn’t exist, or exists without a lifetime.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default connection isn’t defined or its configuration is invalid, or when Redis returns an error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
