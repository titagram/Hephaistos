> Laravel Rust 0.1.4 · `laravel::http::PendingStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.PendingStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#184)

[laravel](../index.md)::[http](index.md)

# Struct PendingStore 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#184)

``` rust
pub struct PendingStore<'a> { /* private fields */ }
```

An upload waiting to be copied to a storage disk, from [`UploadedFile::store`](struct.UploadedFile.md#method.store "method laravel::http::UploadedFile::store") or [`UploadedFile::store_as`](struct.UploadedFile.md#method.store_as "method laravel::http::UploadedFile::store_as"). Awaiting it copies the file and returns its path on the disk.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#192)

### `impl PendingStore<'_>`

<a id="method.disk"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#194)

#### `pub fn disk(self, name: impl Into<String>) -> PendingStore<'_>`

Copy to this configured disk, such as `"s3"`, instead of the default.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#182)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingStore](struct.PendingStore.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/upload.rs#182)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/upload.rs#11)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingStore](struct.PendingStore.md)\<'a\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/upload.rs#12)

#### `type Output = Result<String, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/upload.rs#13)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingStore<'a> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/upload.rs#15)

#### `fn into_future(self) -> <PendingStore<'a> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
