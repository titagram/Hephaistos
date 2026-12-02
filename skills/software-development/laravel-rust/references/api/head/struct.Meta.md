> Laravel Rust 0.1.4 · `laravel::head::Meta` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.Meta.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#217)

[laravel](../index.md)::[head](index.md)

# Struct Meta 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#217)

``` rust
pub struct Meta { /* private fields */ }
```

A `<meta>` tag, for tags without a method of their own.

[`Head::meta`](struct.Head.md#method.meta "method laravel::head::Head::meta") picks the attribute from the name. Build a `Meta` to pick it yourself or to add a media query:

``` rust
use laravel::head::{Head, Media, Meta};

let head = Head::new().meta_tag(Meta::name("theme-color", "#111827").media(Media::Dark));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#239)

### `impl Meta`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#241)

#### `pub fn name(name: impl Into<String>, content: impl Into<String>) -> Meta`

Creates a `<meta name=".." content="..">` tag.

<a id="method.property"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#246)

#### `pub fn property(name: impl Into<String>, content: impl Into<String>) -> Meta`

Creates a `<meta property=".." content="..">` tag, the form Open Graph uses.

<a id="method.media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#252)

#### `pub fn media(self, media: impl Into<Media>) -> Meta`

Applies the tag only when a media query matches, such as [`Media::Dark`](enum.Media.md#variant.Dark "variant laravel::head::Media::Dark"). Tags with different media queries are separate tags.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

### `impl Clone for Meta`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

#### `fn clone(&self) -> Meta`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

### `impl Debug for Meta`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

### `impl Eq for Meta`

<a id="impl-PartialEq-for-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

### `impl PartialEq for Meta`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

#### `fn eq(&self, other: &Meta) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#215)

### `impl StructuralPartialEq for Meta`
