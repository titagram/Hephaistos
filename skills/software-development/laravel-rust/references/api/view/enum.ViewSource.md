> Laravel Rust 0.1.4 · `laravel::view::ViewSource` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/enum.ViewSource.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#31)

[laravel](../index.md)::[view](index.md)

# Enum ViewSource 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#31)

``` rust
#[non_exhaustive]pub enum ViewSource {
    Directory(PathBuf),
    Embedded(Embedded),
}
```

Where a namespace’s views live: a directory, or files embedded in the binary with [`embed!`](../macro.embed.md), as a package’s views are.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Directory"></a>

### Directory([PathBuf](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html))

A directory. A relative directory resolves against the application’s base path.

<a id="variant.Embedded"></a>

### Embedded([Embedded](../embed/struct.Embedded.md))

Files embedded in the binary.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#29)

### `impl Clone for ViewSource`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#29)

#### `fn clone(&self) -> ViewSource`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#29)

### `impl Debug for ViewSource`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#29)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26T%3E-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#50)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\> for [ViewSource](enum.ViewSource.md)

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[OsStr](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsStr.html)\> + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#51)

#### `fn from(directory: &T) -> ViewSource`

Converts to this type from the input type.

<a id="impl-From%3CEmbedded%3E-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#38)

### `impl From<Embedded> for ViewSource`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#39)

#### `fn from(files: Embedded) -> ViewSource`

Converts to this type from the input type.

<a id="impl-From%3CPathBuf%3E-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#44)

### `impl From<PathBuf> for ViewSource`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#45)

#### `fn from(directory: PathBuf) -> ViewSource`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-ViewSource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#56)

### `impl From<String> for ViewSource`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#57)

#### `fn from(directory: String) -> ViewSource`

Converts to this type from the input type.
