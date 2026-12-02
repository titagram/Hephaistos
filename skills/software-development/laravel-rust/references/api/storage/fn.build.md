> Laravel Rust 0.1.4 · `laravel::storage::build` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.build.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#277)

[laravel](../index.md)::[storage](index.md)

# Function build 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#277)

``` rust
pub fn build(config: impl Into<DiskConfig>) -> Result<Disk, Error>
```

Creates a disk from `config` without naming it, as [`StorageManager::build`](struct.StorageManager.md#method.build "method laravel::storage::StorageManager::build") does.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the configuration is invalid or names a disk that isn’t defined.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
