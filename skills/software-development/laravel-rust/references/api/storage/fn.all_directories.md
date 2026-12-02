> Laravel Rust 0.1.4 · `laravel::storage::all_directories` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.all_directories.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

[laravel](../index.md)::[storage](index.md)

# Function all_directories 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#389)

``` rust
pub fn all_directories(
    path: &str,
) -> Result<Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>, Error>
```

The directories in a directory and its subdirectories on the default disk. See [`Disk::all_directories`](struct.Disk.md#method.all_directories "method laravel::storage::Disk::all_directories").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved. The stream yields invalid-path and listing errors as items.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
