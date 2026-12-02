> Laravel Rust 0.1.4 · `laravel::head::Robots` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.Robots.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#597)

[laravel](../index.md)::[head](index.md)

# Enum Robots 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#597)

``` rust
pub enum Robots {
    All,
    None,
    Index,
    NoIndex,
    Follow,
    NoFollow,
    NoArchive,
    NoSnippet,
    NoImageIndex,
    NoTranslate,
    MaxSnippet(i32),
    MaxImagePreview(ImagePreview),
    MaxVideoPreview(i32),
}
```

A robots directive, for [`Head::robots`](struct.Head.md#method.robots "method laravel::head::Head::robots").

One directive or several read the same way: `robots(Robots::None)` and `robots([Robots::NoIndex, Robots::Follow])`.

<a id="variants"></a>

## Variants

<a id="variant.All"></a>

### All

`all`.

<a id="variant.None"></a>

### None

`none`.

<a id="variant.Index"></a>

### Index

`index`.

<a id="variant.NoIndex"></a>

### NoIndex

`noindex`.

<a id="variant.Follow"></a>

### Follow

`follow`.

<a id="variant.NoFollow"></a>

### NoFollow

`nofollow`.

<a id="variant.NoArchive"></a>

### NoArchive

`noarchive`.

<a id="variant.NoSnippet"></a>

### NoSnippet

`nosnippet`.

<a id="variant.NoImageIndex"></a>

### NoImageIndex

`noimageindex`.

<a id="variant.NoTranslate"></a>

### NoTranslate

`notranslate`.

<a id="variant.MaxSnippet"></a>

### MaxSnippet([i32](https://doc.rust-lang.org/nightly/std/primitive.i32.html))

`max-snippet:{n}`, with `-1` for no limit.

<a id="variant.MaxImagePreview"></a>

### MaxImagePreview([ImagePreview](enum.ImagePreview.md))

`max-image-preview:{size}`.

<a id="variant.MaxVideoPreview"></a>

### MaxVideoPreview([i32](https://doc.rust-lang.org/nightly/std/primitive.i32.html))

`max-video-preview:{seconds}`, with `-1` for no limit.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl Clone for Robots`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

#### `fn clone(&self) -> Robots`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl Copy for Robots`

<a id="impl-Debug-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl Debug for Robots`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl Eq for Robots`

<a id="impl-IntoIterator-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#646)

### `impl IntoIterator for Robots`

<a id="associatedtype.Item"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#647)

#### `type Item = Robots`

The type of the elements being iterated over.

<a id="associatedtype.IntoIter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#648)

#### `type IntoIter = Once<Robots>`

Which kind of iterator are we turning this into?

<a id="method.into_iter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#650)

#### `fn into_iter(self) -> <Robots as IntoIterator>::IntoIter`

Creates an iterator from a value. [Read more](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#tymethod.into_iter)

<a id="impl-PartialEq-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl PartialEq for Robots`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

#### `fn eq(&self, other: &Robots) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#596)

### `impl StructuralPartialEq for Robots`
