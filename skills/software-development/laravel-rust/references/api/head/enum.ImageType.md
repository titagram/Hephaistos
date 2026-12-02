> Laravel Rust 0.1.4 · `laravel::head::ImageType` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.ImageType.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#461)

[laravel](../index.md)::[head](index.md)

# Enum ImageType 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#461)

``` rust
pub enum ImageType {
    Avif,
    Gif,
    Ico,
    Jpeg,
    Png,
    Svg,
    Webp,
}
```

An image’s MIME type.

<a id="variants"></a>

## Variants

<a id="variant.Avif"></a>

### Avif

`image/avif`.

<a id="variant.Gif"></a>

### Gif

`image/gif`.

<a id="variant.Ico"></a>

### Ico

`image/x-icon`.

<a id="variant.Jpeg"></a>

### Jpeg

`image/jpeg`.

<a id="variant.Png"></a>

### Png

`image/png`.

<a id="variant.Svg"></a>

### Svg

`image/svg+xml`.

<a id="variant.Webp"></a>

### Webp

`image/webp`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl Clone for ImageType`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

#### `fn clone(&self) -> ImageType`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl Copy for ImageType`

<a id="impl-Debug-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl Debug for ImageType`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl Eq for ImageType`

<a id="impl-PartialEq-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl PartialEq for ImageType`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

#### `fn eq(&self, other: &ImageType) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ImageType"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#460)

### `impl StructuralPartialEq for ImageType`
