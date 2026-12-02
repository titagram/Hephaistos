> Laravel Rust 0.1.4 · `laravel::head::TwitterImage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.TwitterImage.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#970)

[laravel](../index.md)::[head](index.md)

# Struct TwitterImage 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#970)

``` rust
pub struct TwitterImage { /* private fields */ }
```

A Twitter card image, which renders as `twitter:image` and `twitter:image:alt`. A URL converts into a `TwitterImage`.

Without a Twitter image, a card uses the first Open Graph image.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#975)

### `impl TwitterImage`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#977)

#### `pub fn new(url: impl Into<String>) -> TwitterImage`

Creates a Twitter card image at `url`.

<a id="method.alt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#985)

#### `pub fn alt(self, alt: impl Into<String>) -> TwitterImage`

Sets a description of the image, which renders as `twitter:image:alt`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

### `impl Clone for TwitterImage`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

#### `fn clone(&self) -> TwitterImage`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

### `impl Debug for TwitterImage`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

### `impl Eq for TwitterImage`

<a id="impl-From%3C%26String%3E-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for TwitterImage`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> TwitterImage`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for TwitterImage`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> TwitterImage`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for TwitterImage`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> TwitterImage`

Converts to this type from the input type.

<a id="impl-PartialEq-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

### `impl PartialEq for TwitterImage`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

#### `fn eq(&self, other: &TwitterImage) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TwitterImage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#968)

### `impl StructuralPartialEq for TwitterImage`
