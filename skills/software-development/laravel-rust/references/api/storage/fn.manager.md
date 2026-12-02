> Laravel Rust 0.1.4 · `laravel::storage::manager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.manager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#233)

[laravel](../index.md)::[storage](index.md)

# Function manager 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#233)

``` rust
pub fn manager() -> Inject<StorageManager>
```

Resolves the application’s storage manager from the application context.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
