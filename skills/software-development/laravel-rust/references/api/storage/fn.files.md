> Laravel Rust 0.1.4 · `laravel::storage::files` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.files.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

[laravel](../index.md)::[storage](index.md)

# Function files 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

``` rust
pub fn files(
    path: &str,
) -> Result<Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>, Error>
```

The files directly in a directory on the default disk. See [`Disk::files`](struct.Disk.md#method.files "method laravel::storage::Disk::files").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved. The stream yields invalid-path and listing errors as items.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
