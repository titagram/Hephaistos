> Laravel Rust 0.1.4 · `laravel::storage::default_disk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.default_disk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#263)

[laravel](../index.md)::[storage](index.md)

# Function default_disk 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#263)

``` rust
pub fn default_disk() -> Result<Disk, Error>
```

Returns the default disk, from the application context, as [`StorageManager::default_disk`](struct.StorageManager.md#method.default_disk "method laravel::storage::StorageManager::default_disk") does.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk isn’t defined or its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
