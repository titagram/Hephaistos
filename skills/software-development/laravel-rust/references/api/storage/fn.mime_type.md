> Laravel Rust 0.1.4 · `laravel::storage::mime_type` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.mime_type.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function mime_type 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn mime_type(
    path: &str,
) -> impl Future<Output = Result<Option<String>, Error>>
```

A file’s MIME type on the default disk. See [`Disk::mime_type`](struct.Disk.md#method.mime_type "method laravel::storage::Disk::mime_type").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
