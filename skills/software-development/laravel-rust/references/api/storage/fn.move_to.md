> Laravel Rust 0.1.4 · `laravel::storage::move_to` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.move_to.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

[laravel](../index.md)::[storage](index.md)

# Function move_to 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#302)

``` rust
pub fn move_to(
    path: &str,
    destination: &str,
) -> impl Future<Output = Result<(), Error>>
```

Moves a file to `destination` on the default disk. See [`Disk::move_to`](struct.Disk.md#method.move_to "method laravel::storage::Disk::move_to").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when the [`Disk`](struct.Disk.md "struct laravel::storage::Disk") method of the same name fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
