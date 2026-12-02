> Laravel Rust 0.1.4 · `laravel::search::Kind` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/enum.Kind.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#95)

[laravel](../index.md)::[search](index.md)

# Enum Kind 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#95)

``` rust
pub enum Kind {
    Text,
    Integer,
    Float,
    Bool,
    Timestamp,
    Date,
    Id,
}
```

The type of a field’s values in the index.

<a id="variants"></a>

## Variants

<a id="variant.Text"></a>

### Text

A `String`.

<a id="variant.Integer"></a>

### Integer

A signed or unsigned integer.

<a id="variant.Float"></a>

### Float

An `f32` or `f64`.

<a id="variant.Bool"></a>

### Bool

A `bool`.

<a id="variant.Timestamp"></a>

### Timestamp

A `Timestamp`, stored as Unix seconds.

<a id="variant.Date"></a>

### Date

A `Date`, stored as the Unix seconds of its midnight in UTC.

<a id="variant.Id"></a>

### Id

A `Uuid` or `Ulid`, stored as text.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl Clone for Kind`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

#### `fn clone(&self) -> Kind`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl Copy for Kind`

<a id="impl-Debug-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl Debug for Kind`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl Eq for Kind`

<a id="impl-PartialEq-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl PartialEq for Kind`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

#### `fn eq(&self, other: &Kind) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Kind"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#94)

### `impl StructuralPartialEq for Kind`
