> Laravel Rust 0.1.4 · `laravel::head::TwitterCard` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/enum.TwitterCard.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#570)

[laravel](../index.md)::[head](index.md)

# Enum TwitterCard 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#570)

``` rust
pub enum TwitterCard {
    Summary,
    SummaryLargeImage,
    App,
    Player,
}
```

A Twitter card type: `twitter:card`.

<a id="variants"></a>

## Variants

<a id="variant.Summary"></a>

### Summary

`summary`.

<a id="variant.SummaryLargeImage"></a>

### SummaryLargeImage

`summary_large_image`.

<a id="variant.App"></a>

### App

`app`.

<a id="variant.Player"></a>

### Player

`player`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl Clone for TwitterCard`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

#### `fn clone(&self) -> TwitterCard`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl Copy for TwitterCard`

<a id="impl-Debug-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl Debug for TwitterCard`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl Eq for TwitterCard`

<a id="impl-PartialEq-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl PartialEq for TwitterCard`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

#### `fn eq(&self, other: &TwitterCard) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TwitterCard"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#569)

### `impl StructuralPartialEq for TwitterCard`
