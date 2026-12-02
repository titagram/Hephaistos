> Laravel Rust 0.1.4 · `laravel::head::OgImage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.OgImage.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#872)

[laravel](../index.md)::[head](index.md)

# Struct OgImage 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#872)

``` rust
pub struct OgImage(/* private fields */);
```

An Open Graph image, which renders as `og:image` and its properties. A URL converts into an `OgImage`.

``` rust
use laravel::head::{Head, ImageType, OgImage};

let head = Head::new()
    .og_image(OgImage::new("https://example.com/hero.jpg").alt("The hero").size(1200, 630).mime(ImageType::Jpeg))
    .og_image("https://example.com/gallery.jpg");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#874)

### `impl OgImage`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#876)

#### `pub fn new(url: impl Into<String>) -> OgImage`

Creates an Open Graph image at `url`.

<a id="method.secure_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#881)

#### `pub fn secure_url(self, url: impl Into<String>) -> OgImage`

Sets the image’s `https` URL, which renders as `og:image:secure_url`.

<a id="method.mime"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#887)

#### `pub fn mime(self, mime: ImageType) -> OgImage`

Sets the image’s MIME type, which renders as `og:image:type`.

<a id="method.size"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#894)

#### `pub const fn size(self, width: u32, height: u32) -> OgImage`

Sets the image’s width and height in pixels, which render as `og:image:width` and `og:image:height`.

<a id="method.alt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#901)

#### `pub fn alt(self, alt: impl Into<String>) -> OgImage`

Sets a description of the image, which renders as `og:image:alt`. When the head has no `twitter:image:alt`, Twitter cards use this description.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

### `impl Clone for OgImage`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

#### `fn clone(&self) -> OgImage`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

### `impl Debug for OgImage`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

### `impl Eq for OgImage`

<a id="impl-From%3C%26String%3E-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for OgImage`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> OgImage`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for OgImage`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> OgImage`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for OgImage`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> OgImage`

Converts to this type from the input type.

<a id="impl-PartialEq-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

### `impl PartialEq for OgImage`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

#### `fn eq(&self, other: &OgImage) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-OgImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#870)

### `impl StructuralPartialEq for OgImage`
