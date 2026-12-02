> Laravel Rust 0.1.4 · `laravel::storage::Metadata` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Metadata.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#19)

[laravel](../index.md)::[storage](index.md)

# Struct Metadata 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#19)

``` rust
#[non_exhaustive]pub struct Metadata {
    pub size: u64,
    pub content_type: Option<String>,
    pub last_modified: Option<SystemTime>,
}
```

A file’s size, MIME type, and modification time.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.size"></a>

[§](#structfield.size)`size: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

The file’s size in bytes.

<a id="structfield.content_type"></a>

[§](#structfield.content_type)`content_type: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The file’s MIME type, or `None` when the disk doesn’t know it.

<a id="structfield.last_modified"></a>

[§](#structfield.last_modified)`last_modified: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>SystemTime</code>](https://doc.rust-lang.org/nightly/std/time/struct.SystemTime.html)`>`

When the file was last modified, or `None` when the disk doesn’t report it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#17)

### `impl Clone for Metadata`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#17)

#### `fn clone(&self) -> Metadata`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#17)

### `impl Debug for Metadata`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/disk.rs#17)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
