> Laravel Rust 0.1.4 · `laravel::storage::read_stream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.read_stream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function read_stream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn read_stream(path: &str) -> impl Future<Output = Result<ReadFile, Error>>
```

Opens a file on the default disk for streaming. See [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
