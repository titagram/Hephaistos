> Laravel Rust 0.1.4 · `laravel::storage::directory_exists` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.directory_exists.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function directory_exists 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn directory_exists(path: &str) -> impl Future<Output = Result<bool, Error>>
```

Whether a directory exists on the default disk. See [`Disk::directory_exists`](struct.Disk.md#method.directory_exists "method laravel::storage::Disk::directory_exists").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
