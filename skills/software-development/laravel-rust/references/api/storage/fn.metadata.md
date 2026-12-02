> Laravel Rust 0.1.4 · `laravel::storage::metadata` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.metadata.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function metadata 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn metadata(path: &str) -> impl Future<Output = Result<Metadata, Error>>
```

A file’s size, MIME type, and modification time on the default disk. See [`Disk::metadata`](struct.Disk.md#method.metadata "method laravel::storage::Disk::metadata").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
