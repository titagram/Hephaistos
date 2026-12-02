> Laravel Rust 0.1.4 · `laravel::view::ViewFile` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.ViewFile.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#65)

[laravel](../index.md)::[view](index.md)

# Struct ViewFile 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#65)

``` rust
#[non_exhaustive]pub struct ViewFile {
    pub path: PathBuf,
    pub extension: String,
    /* private fields */
}
```

A view’s file, and the extension that picks its engine.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.path"></a>

[§](#structfield.path)`path: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The file, or the path it was embedded from, for messages.

<a id="structfield.extension"></a>

[§](#structfield.extension)`extension: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The file’s extension, without the dot.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#73)

### `impl ViewFile`

<a id="method.contents"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#80)

#### `pub fn contents(&self) -> Result<Cow<'static, str>, Error>`

Reads the file’s contents, from the binary when the file is embedded, and otherwise from its path.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the file can’t be read or isn’t UTF-8.

<a id="method.is_embedded"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#93)

#### `pub const fn is_embedded(&self) -> bool`

Whether the file is embedded in the binary, rather than read from disk.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

### `impl Clone for ViewFile`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

#### `fn clone(&self) -> ViewFile`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#98)

### `impl Debug for ViewFile`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#99)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

### `impl Eq for ViewFile`

<a id="impl-PartialEq-for-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

### `impl PartialEq for ViewFile`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

#### `fn eq(&self, other: &ViewFile) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ViewFile"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#63)

### `impl StructuralPartialEq for ViewFile`
