> Laravel Rust 0.1.4 · `laravel::storage::copy` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.copy.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function copy 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn copy(
    path: &str,
    destination: &str,
) -> impl Future<Output = Result<(), Error>>
```

Copies a file to `destination` on the default disk. See [`Disk::copy`](struct.Disk.md#method.copy "method laravel::storage::Disk::copy").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
