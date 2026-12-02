> Laravel Rust 0.1.4 · `laravel::search::Text` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/enum.Text.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#84)

[laravel](../index.md)::[search](index.md)

# Enum Text 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#84)

``` rust
pub enum Text {
    Contains,
    Prefix,
    FullText,
}
```

How a search matches a text field.

<a id="variants"></a>

## Variants

<a id="variant.Contains"></a>

### Contains

`#[search]`: the field contains the terms.

<a id="variant.Prefix"></a>

### Prefix

`#[search(prefix)]`: the field starts with the terms.

<a id="variant.FullText"></a>

### FullText

`#[search(full_text)]`: the field has the terms’ words, through a full-text index.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl Clone for Text`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

#### `fn clone(&self) -> Text`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl Copy for Text`

<a id="impl-Debug-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl Debug for Text`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl Eq for Text`

<a id="impl-PartialEq-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl PartialEq for Text`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

#### `fn eq(&self, other: &Text) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Text"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#83)

### `impl StructuralPartialEq for Text`
