> Laravel Rust 0.1.4 · `laravel::head::OgType` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.OgType.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#543)

[laravel](../index.md)::[head](index.md)

# Enum OgType 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#543)

``` rust
pub enum OgType {
    Website,
    Article,
    Profile,
    Book,
    Other(String),
}
```

An Open Graph object type: `og:type`.

<a id="variants"></a>

## Variants

<a id="variant.Website"></a>

### Website

`website`.

<a id="variant.Article"></a>

### Article

`article`.

<a id="variant.Profile"></a>

### Profile

`profile`.

<a id="variant.Book"></a>

### Book

`book`.

<a id="variant.Other"></a>

### Other([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Any other type, as written, such as `video.movie`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OgType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

### `impl Clone for OgType`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

#### `fn clone(&self) -> OgType`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OgType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

### `impl Debug for OgType`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-OgType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

### `impl Eq for OgType`

<a id="impl-PartialEq-for-OgType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

### `impl PartialEq for OgType`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

#### `fn eq(&self, other: &OgType) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-OgType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#542)

### `impl StructuralPartialEq for OgType`
