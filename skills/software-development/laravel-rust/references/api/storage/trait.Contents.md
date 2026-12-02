> Laravel Rust 0.1.4 · `laravel::storage::Contents` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/trait.Contents.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1007)

[laravel](../index.md)::[storage](index.md)

# Trait Contents 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1007)

``` rust
pub trait Contents {
    // Required method
    fn into_bytes(self) -> Bytes;
}
```

What [`Disk::put`](struct.Disk.md#method.put "method laravel::storage::Disk::put") writes. Owned bytes or text are taken without copying, and a borrowed `&str`, `&String`, `&[u8]`, or `&Vec<u8>` is copied.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1009)

#### `fn into_bytes(self) -> Bytes`

Converts the contents into the bytes to write.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Contents-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

### `impl Contents for &String`

<a id="method.into_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-%26Vec%3Cu8%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

### `impl Contents for &Vec<u8>`

<a id="method.into_bytes-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-%26%5Bu8%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

### `impl Contents for &[u8]`

<a id="method.into_bytes-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

### `impl Contents for &str`

<a id="method.into_bytes-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-Box%3C%5Bu8%5D%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

### `impl Contents for Box<[u8]>`

<a id="method.into_bytes-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

### `impl Contents for String`

<a id="method.into_bytes-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

#### `fn into_bytes(self) -> Bytes`

<a id="impl-Contents-for-Vec%3Cu8%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

### `impl Contents for Vec<u8>`

<a id="method.into_bytes-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

#### `fn into_bytes(self) -> Bytes`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1036)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Contents](trait.Contents.md) for &\[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_bytes-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1037)

#### `fn into_bytes(self) -> Bytes`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Contents-for-%26Bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1034)

### `impl Contents for &Bytes`

<a id="impl-Contents-for-Bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#1022)

### `impl Contents for Bytes`
