> Laravel Rust 0.1.4 · `laravel::storage::last_modified` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.last_modified.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function last_modified 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn last_modified(
    path: &str,
) -> impl Future<Output = Result<Option<SystemTime>, Error>>
```

When a file on the default disk was last modified. See [`Disk::last_modified`](struct.Disk.md#method.last_modified "method laravel::storage::Disk::last_modified").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
