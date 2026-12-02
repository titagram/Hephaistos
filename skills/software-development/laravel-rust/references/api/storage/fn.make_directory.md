> Laravel Rust 0.1.4 · `laravel::storage::make_directory` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.make_directory.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function make_directory 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn make_directory(path: &str) -> impl Future<Output = Result<(), Error>>
```

Creates a directory on the default disk. See [`Disk::make_directory`](struct.Disk.md#method.make_directory "method laravel::storage::Disk::make_directory").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
