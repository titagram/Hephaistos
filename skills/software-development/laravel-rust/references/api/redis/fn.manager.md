> Laravel Rust 0.1.4 · `laravel::redis::manager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/fn.manager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#153)

[laravel](../index.md)::[redis](index.md)

# Function manager 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#153)

``` rust
pub fn manager() -> Inject<RedisManager>
```

Resolve the application’s Redis manager from its context.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
