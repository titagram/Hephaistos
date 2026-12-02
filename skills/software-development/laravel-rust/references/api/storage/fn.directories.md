> Laravel Rust 0.1.4 · `laravel::storage::directories` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.directories.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

[laravel](../index.md)::[storage](index.md)

# Function directories 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

``` rust
pub fn directories(
    path: &str,
) -> Result<Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>, Error>
```

The directories directly in a directory on the default disk. See [`Disk::directories`](struct.Disk.md#method.directories "method laravel::storage::Disk::directories").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved. The stream yields invalid-path and listing errors as items.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
