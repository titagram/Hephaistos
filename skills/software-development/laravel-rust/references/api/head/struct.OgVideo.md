> Laravel Rust 0.1.4 · `laravel::head::OgVideo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.OgVideo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#911)

[laravel](../index.md)::[head](index.md)

# Struct OgVideo 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#911)

``` rust
pub struct OgVideo(/* private fields */);
```

An Open Graph video, which renders as `og:video` and its properties. A URL converts into an `OgVideo`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#913)

### `impl OgVideo`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#915)

#### `pub fn new(url: impl Into<String>) -> OgVideo`

Creates an Open Graph video at `url`.

<a id="method.secure_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#920)

#### `pub fn secure_url(self, url: impl Into<String>) -> OgVideo`

Sets the video’s `https` URL, which renders as `og:video:secure_url`.

<a id="method.mime"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#926)

#### `pub fn mime(self, mime: impl Into<String>) -> OgVideo`

Sets the video’s MIME type, such as `video/mp4`, which renders as `og:video:type`.

<a id="method.size"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#933)

#### `pub const fn size(self, width: u32, height: u32) -> OgVideo`

Sets the video’s width and height in pixels, which render as `og:video:width` and `og:video:height`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

### `impl Clone for OgVideo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

#### `fn clone(&self) -> OgVideo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

### `impl Debug for OgVideo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

### `impl Eq for OgVideo`

<a id="impl-From%3C%26String%3E-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for OgVideo`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> OgVideo`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for OgVideo`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> OgVideo`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for OgVideo`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> OgVideo`

Converts to this type from the input type.

<a id="impl-PartialEq-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

### `impl PartialEq for OgVideo`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

#### `fn eq(&self, other: &OgVideo) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-OgVideo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#909)

### `impl StructuralPartialEq for OgVideo`
