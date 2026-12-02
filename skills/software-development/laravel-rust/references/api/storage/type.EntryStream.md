> Laravel Rust 0.1.4 · `laravel::storage::EntryStream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/type.EntryStream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#14)

[laravel](../index.md)::[storage](index.md)

# Type Alias EntryStream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#14)

``` rust
pub type EntryStream = Pin<Box<dyn Stream<Item = Result<String, Error>> + Send>>;
```

A stream of file or directory paths, relative to the disk’s root. The disk reads the paths as the stream is polled.

<a id="aliased-type"></a>

## Aliased Type

``` rust
#[repr(transparent)]pub struct EntryStream { /* private fields */ }
```
