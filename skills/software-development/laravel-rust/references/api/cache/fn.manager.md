> Laravel Rust 0.1.4 · `laravel::cache::manager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.manager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#305)

[laravel](../index.md)::[cache](index.md)

# Function manager 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#305)

``` rust
pub fn manager() -> Inject<CacheManager>
```

Resolve the application’s cache manager from its context.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
