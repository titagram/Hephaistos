> Laravel Rust 0.1.4 · `laravel::storage::download` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.download.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#412)

[laravel](../index.md)::[storage](index.md)

# Function download 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#412)

``` rust
pub fn download(path: &str) -> Result<FileResponse, Error>
```

Returns a response that sends a file on the default disk as a download. See [`Disk::download`](struct.Disk.md#method.download "method laravel::storage::Disk::download").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved or the path is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
