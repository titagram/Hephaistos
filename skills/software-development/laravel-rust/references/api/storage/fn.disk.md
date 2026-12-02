> Laravel Rust 0.1.4 · `laravel::storage::disk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.disk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#248)

[laravel](../index.md)::[storage](index.md)

# Function disk 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#248)

``` rust
pub fn disk(name: &str) -> Result<Disk, Error>
```

Returns the disk with this name, from the application context, as [`StorageManager::disk`](struct.StorageManager.md#method.disk "method laravel::storage::StorageManager::disk") does.

<a id="errors"></a>

## [§](#errors)Errors

Fails when no disk has the name or the disk’s configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
