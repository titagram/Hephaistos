> Laravel Rust 0.1.4 · `laravel::head::Media` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.Media.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#434)

[laravel](../index.md)::[head](index.md)

# Enum Media 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#434)

``` rust
pub enum Media {
    Light,
    Dark,
    Portrait,
    Landscape,
    Query(String),
}
```

A media query, for tags such as [`Head::theme_color_for`](struct.Head.md#method.theme_color_for "method laravel::head::Head::theme_color_for").

<a id="variants"></a>

## Variants

<a id="variant.Light"></a>

### Light

`(prefers-color-scheme: light)`.

<a id="variant.Dark"></a>

### Dark

`(prefers-color-scheme: dark)`.

<a id="variant.Portrait"></a>

### Portrait

`(orientation: portrait)`.

<a id="variant.Landscape"></a>

### Landscape

`(orientation: landscape)`.

<a id="variant.Query"></a>

### Query([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Any media query, as written.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

### `impl Clone for Media`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

#### `fn clone(&self) -> Media`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

### `impl Debug for Media`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

### `impl Eq for Media`

<a id="impl-From%3C%26String%3E-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&String> for Media`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &String) -> Media`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<&str> for Media`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: &str) -> Media`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

### `impl From<String> for Media`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#1014)

#### `fn from(text: String) -> Media`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

### `impl PartialEq for Media`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

#### `fn eq(&self, other: &Media) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Media"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#433)

### `impl StructuralPartialEq for Media`
