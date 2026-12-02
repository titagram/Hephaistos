> Laravel Rust 0.1.4 · `laravel::storage::delete` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.delete.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function delete 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn delete(path: &str) -> impl Future<Output = Result<(), Error>>
```

Deletes a file from the default disk. See [`Disk::delete`](struct.Disk.md#method.delete "method laravel::storage::Disk::delete").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
