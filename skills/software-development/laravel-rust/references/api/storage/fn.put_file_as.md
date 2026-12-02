> Laravel Rust 0.1.4 · `laravel::storage::put_file_as` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.put_file_as.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function put_file_as 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn put_file_as(
    directory: &str,
    file: &UploadedFile,
    name: &str,
) -> impl Future<Output = Result<String, Error>>
```

Stores an upload as `directory/name` on the default disk, and returns its path. See [`Disk::put_file_as`](struct.Disk.md#method.put_file_as "method laravel::storage::Disk::put_file_as").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
