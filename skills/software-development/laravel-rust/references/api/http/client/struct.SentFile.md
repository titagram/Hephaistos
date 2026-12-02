> Laravel Rust 0.1.4 · `laravel::http::client::SentFile` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.SentFile.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#122)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct SentFile 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#122)

``` rust
pub struct SentFile { /* private fields */ }
```

A file attached to a sent request, with its contents, for assertions.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SentFile"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#129)

### `impl SentFile`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#131)

#### `pub fn name(&self) -> &str`

The name of the form field the file was attached under.

<a id="method.file_name"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#136)

#### `pub fn file_name(&self) -> &str`

The file name that the request sent with the file.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#141)

#### `pub fn content_type(&self) -> &str`

The file’s content type: the type that was set, or a type guessed from the file name.

<a id="method.contents"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#146)

#### `pub fn contents(&self) -> &[u8] ⓘ`

The file’s contents.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SentFile"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#121)

### `impl Clone for SentFile`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#121)

#### `fn clone(&self) -> SentFile`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SentFile"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#121)

### `impl Debug for SentFile`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#121)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
