> Laravel Rust 0.1.4 · `laravel::embed::Embedded` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/embed/struct.Embedded.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#17)

[laravel](../index.md)::[embed](index.md)

# Struct Embedded 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#17)

``` rust
pub struct Embedded { /* private fields */ }
```

A directory’s files, embedded in the binary with [`embed!`](../macro.embed.md), as in `laravel::embed!("resources/views")`.

When `APP_DEBUG` is on and the original directory still exists, Laravel reads files from that directory instead, so edits show without a rebuild. Otherwise, as in production, Laravel uses the embedded files. `embed!` skips files whose names start with a dot, and a new file needs a rebuild.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Embedded"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#23)

### `impl Embedded`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#38)

#### `pub fn get(&self, path: &str) -> Option<&'static [u8]>`

Returns the embedded file at `path` in the directory, such as `css/app.css`, or `None` when there’s no such file.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Embedded"></a>



### `impl Clone for Embedded`

<a id="method.clone"></a>



#### `fn clone(&self) -> Embedded`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Embedded"></a>



### `impl Copy for Embedded`

<a id="impl-Debug-for-Embedded"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#89)

### `impl Debug for Embedded`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#90)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-EmbeddedInternals-for-Embedded"></a>



### `impl EmbeddedInternals for Embedded`

<a id="method.files"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#64)

#### `fn files(&self) -> impl ExactSizeIterator`

Every embedded file, as `(path, bytes)`.

<a id="method.on_disk"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#68)

#### `fn on_disk(&self, debug: bool) -> bool`

Whether to read files from the source directory on disk instead of the embedded bytes.

<a id="method.read"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#72)

#### `fn read(&self, path: &str, debug: bool) -> Option<Cow<'static, [u8]>>`

Read a file from disk when `on_disk(debug)` is true, or from the embedded bytes.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/embed.rs#84)

#### `fn path(&self, path: &str) -> PathBuf`

The path to `path` inside the embedded source directory.

<a id="impl-From%3CEmbedded%3E-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#38)

### `impl From<Embedded> for ViewSource`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#39)

#### `fn from(files: Embedded) -> ViewSource`

Converts to this type from the input type.
