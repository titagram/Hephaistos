> Laravel Rust 0.1.4 · `laravel::storage::ReadFile` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.ReadFile.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#31)

[laravel](../index.md)::[storage](index.md)

# Struct ReadFile 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#31)

``` rust
#[non_exhaustive]pub struct ReadFile {
    pub metadata: Metadata,
    pub stream: Pin<Box<dyn Stream<Item = Result<Bytes, Error>> + Send>>,
}
```

An open file, which [`Disk::read_stream`](struct.Disk.md#method.read_stream "method laravel::storage::Disk::read_stream") returns. Its metadata describes the same file that the stream reads, even when another writer replaces the file while it is being read.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.metadata"></a>

[§](#structfield.metadata)`metadata: `[<code>Metadata</code>](struct.Metadata.md)

The file’s size, MIME type, and modification time.

<a id="structfield.stream"></a>

[§](#structfield.stream)`stream: `[<code>Pin</code>](https://doc.rust-lang.org/nightly/core/pin/struct.Pin.html)`<`[<code>Box</code>](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)`<dyn `[<code>Stream</code>](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)`<Item = `[<code>Result</code>](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)`<`[<code>Bytes</code>](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html)`, `[<code>Error</code>](../struct.Error.md)`>> + `[<code>Send</code>](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html)`>>`

The file’s contents. A read that fails partway yields an error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ReadFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#38)

### `impl Debug for ReadFile`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
