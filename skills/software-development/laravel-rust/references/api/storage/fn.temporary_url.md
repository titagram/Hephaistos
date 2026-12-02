> Laravel Rust 0.1.4 · `laravel::storage::temporary_url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.temporary_url.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function temporary_url 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn temporary_url(
    path: &str,
    expiration: impl Into<Moment>,
) -> impl Future<Output = Result<String, Error>>
```

A URL that downloads a file from the default disk until `expiration`. See [`Disk::temporary_url`](struct.Disk.md#method.temporary_url "method laravel::storage::Disk::temporary_url").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
