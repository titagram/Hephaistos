> Laravel Rust 0.1.4 · `laravel::search::Operator` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/enum.Operator.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#36)

[laravel](../index.md)::[search](index.md)

# Enum Operator 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#36)

``` rust
#[non_exhaustive]pub enum Operator {
    Eq,
    Ne,
    Lt,
    Le,
    Gt,
    Ge,
    In,
    NotIn,
}
```

The operator of a [`Filter`](struct.Filter.md "struct laravel::search::Filter").

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Eq"></a>

### Eq

`=`

<a id="variant.Ne"></a>

### Ne

`!=`

<a id="variant.Lt"></a>

### Lt

`<`

<a id="variant.Le"></a>

### Le

`<=`

<a id="variant.Gt"></a>

### Gt

`>`

<a id="variant.Ge"></a>

### Ge

`>=`

<a id="variant.In"></a>

### In

The field equals one of the values.

<a id="variant.NotIn"></a>

### NotIn

The field equals none of the values.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl Clone for Operator`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

#### `fn clone(&self) -> Operator`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl Copy for Operator`

<a id="impl-Debug-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl Debug for Operator`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl Eq for Operator`

<a id="impl-From%3COperator%3E-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#170)

### `impl From<Operator> for Operator`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#171)

#### `fn from(operator: Operator) -> Operator`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl PartialEq for Operator`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

#### `fn eq(&self, other: &Operator) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Operator"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#34)

### `impl StructuralPartialEq for Operator`
