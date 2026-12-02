> Laravel Rust 0.1.4 · `laravel::storage::put` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.put.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function put 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn put(
    path: &str,
    contents: impl Contents,
) -> impl Future<Output = Result<(), Error>>
```

Writes `contents` to `path` on the default disk, replacing any file there. See [`Disk::put`](struct.Disk.md#method.put "method laravel::storage::Disk::put").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
