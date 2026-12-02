> Laravel Rust 0.1.4 · `laravel::head::Icon` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.Icon.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#688)

[laravel](../index.md)::[head](index.md)

# Struct Icon 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#688)

``` rust
pub struct Icon { /* private fields */ }
```

An icon, for [`Head::icon`](struct.Head.md#method.icon "method laravel::head::Head::icon") and [`Head::apple_touch_icon`](struct.Head.md#method.apple_touch_icon "method laravel::head::Head::apple_touch_icon"). A URL converts into an `Icon`.

``` rust
use laravel::head::{Head, Icon, ImageType};

let head = Head::new()
    .icon(Icon::new("/favicon.svg").mime(ImageType::Svg))
    .apple_touch_icon(Icon::new("/apple-touch-icon.png").sizes("180x180"));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#695)

### `impl Icon`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#697)

#### `pub fn new(href: impl Into<String>) -> Icon`

Creates an icon with the image at `href`.

<a id="method.mime"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#707)

#### `pub const fn mime(self, mime: ImageType) -> Icon`

Sets the image’s MIME type.

<a id="method.sizes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#713)

#### `pub fn sizes(self, sizes: impl Into<String>) -> Icon`

Sets the image’s sizes, such as `32x32` or `any`.

<a id="method.media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#719)

#### `pub fn media(self, media: impl Into<Media>) -> Icon`

Uses the icon only when a media query matches, such as [`Media::Dark`](enum.Media.md#variant.Dark "variant laravel::head::Media::Dark").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

### `impl Clone for Icon`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

#### `fn clone(&self) -> Icon`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

### `impl Debug for Icon`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

### `impl Eq for Icon`

<a id="impl-From%3C%26String%3E-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for Icon`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> Icon`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for Icon`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> Icon`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for Icon`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> Icon`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

### `impl PartialEq for Icon`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

#### `fn eq(&self, other: &Icon) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#686)

### `impl StructuralPartialEq for Icon`
