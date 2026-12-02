> Laravel Rust 0.1.4 · `laravel::head::OgAudio` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.OgAudio.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#943)

[laravel](../index.md)::[head](index.md)

# Struct OgAudio 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#943)

``` rust
pub struct OgAudio(/* private fields */);
```

An Open Graph audio file, which renders as `og:audio` and its properties. A URL converts into an `OgAudio`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#945)

### `impl OgAudio`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#947)

#### `pub fn new(url: impl Into<String>) -> OgAudio`

Creates an Open Graph audio file at `url`.

<a id="method.secure_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#952)

#### `pub fn secure_url(self, url: impl Into<String>) -> OgAudio`

Sets the audio file’s `https` URL, which renders as `og:audio:secure_url`.

<a id="method.mime"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#958)

#### `pub fn mime(self, mime: impl Into<String>) -> OgAudio`

Sets the audio file’s MIME type, such as `audio/mpeg`, which renders as `og:audio:type`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

### `impl Clone for OgAudio`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

#### `fn clone(&self) -> OgAudio`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

### `impl Debug for OgAudio`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

### `impl Eq for OgAudio`

<a id="impl-From%3C%26String%3E-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for OgAudio`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> OgAudio`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for OgAudio`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> OgAudio`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for OgAudio`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> OgAudio`

Converts to this type from the input type.

<a id="impl-PartialEq-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

### `impl PartialEq for OgAudio`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

#### `fn eq(&self, other: &OgAudio) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-OgAudio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#941)

### `impl StructuralPartialEq for OgAudio`
