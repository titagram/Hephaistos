> Laravel Rust 0.1.4 · `laravel::storage::response` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.response.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#427)

[laravel](../index.md)::[storage](index.md)

# Function response 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#427)

``` rust
pub fn response(path: &str) -> Result<FileResponse, Error>
```

Returns a response that shows a file on the default disk in the browser. See [`Disk::response`](struct.Disk.md#method.response "method laravel::storage::Disk::response").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved or the path is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
