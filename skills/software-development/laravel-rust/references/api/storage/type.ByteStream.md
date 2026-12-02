> Laravel Rust 0.1.4 · `laravel::storage::ByteStream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/type.ByteStream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#11)

[laravel](../index.md)::[storage](index.md)

# Type Alias ByteStream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#11)

``` rust
pub type ByteStream = Pin<Box<dyn Stream<Item = Result<Bytes, Error>> + Send>>;
```

A stream of a file’s contents, in chunks. When the read fails partway, the stream yields an error.

<a id="aliased-type"></a>

## Aliased Type

``` rust
#[repr(transparent)]pub struct ByteStream { /* private fields */ }
```
