> Laravel Rust 0.1.4 · `laravel::storage::size` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.size.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function size 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn size(path: &str) -> impl Future<Output = Result<u64, Error>>
```

A file’s size in bytes on the default disk. See [`Disk::size`](struct.Disk.md#method.size "method laravel::storage::Disk::size").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
