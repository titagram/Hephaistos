> Laravel Rust 0.1.4 · `laravel::cache::store` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.store.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#319)

[laravel](../index.md)::[cache](index.md)

# Function store 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#319)

``` rust
pub fn store(name: &str) -> Result<Repository, Error>
```

The store with the given name, from the application’s cache manager. See [`CacheManager::store`](struct.CacheManager.md#method.store "method laravel::cache::CacheManager::store").

<a id="errors"></a>

## [§](#errors)Errors

Fails when no store has the name, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
