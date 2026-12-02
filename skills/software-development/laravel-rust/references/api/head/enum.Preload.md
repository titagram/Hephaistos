> Laravel Rust 0.1.4 · `laravel::head::Preload` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.Preload.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#494)

[laravel](../index.md)::[head](index.md)

# Enum Preload 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#494)

``` rust
pub enum Preload {
    Audio,
    Document,
    Fetch,
    Font,
    Image,
    Script,
    Style,
    Track,
    Video,
    Worker,
}
```

What a [preload](struct.Head.md#method.preload "method laravel::head::Head::preload") fetches: its `as` attribute.

<a id="variants"></a>

## Variants

<a id="variant.Audio"></a>

### Audio

`audio`.

<a id="variant.Document"></a>

### Document

`document`.

<a id="variant.Fetch"></a>

### Fetch

`fetch`.

<a id="variant.Font"></a>

### Font

`font`, which also adds `crossorigin`, since browsers fetch fonts in CORS mode.

<a id="variant.Image"></a>

### Image

`image`.

<a id="variant.Script"></a>

### Script

`script`.

<a id="variant.Style"></a>

### Style

`style`.

<a id="variant.Track"></a>

### Track

`track`.

<a id="variant.Video"></a>

### Video

`video`.

<a id="variant.Worker"></a>

### Worker

`worker`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl Clone for Preload`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

#### `fn clone(&self) -> Preload`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl Copy for Preload`

<a id="impl-Debug-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl Debug for Preload`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl Eq for Preload`

<a id="impl-PartialEq-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl PartialEq for Preload`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

#### `fn eq(&self, other: &Preload) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#493)

### `impl StructuralPartialEq for Preload`
