> Laravel Rust 0.1.4 · `laravel::search::Filter` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Filter.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#24)

[laravel](../index.md)::[search](index.md)

# Struct Filter 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#24)

``` rust
#[non_exhaustive]pub struct Filter {
    pub field: String,
    pub operator: Operator,
    pub value: Value,
}
```

A search’s filter on one field of its index, which an engine translates into its own syntax. A search keeps the documents that pass every one of its filters.

The field is a column name, such as `published`, or the model’s key column. The value is JSON as the index stores it: times are Unix seconds, and UUIDs and ULIDs are text. For [`Operator::In`](enum.Operator.md#variant.In "variant laravel::search::Operator::In") and [`Operator::NotIn`](enum.Operator.md#variant.NotIn "variant laravel::search::Operator::NotIn"), it’s an array of values. An engine receives each value as the application passed it, including `null` for `eq(None)` and `ne(None)`.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.field"></a>

[§](#structfield.field)`field: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The field’s column name.

<a id="structfield.operator"></a>

[§](#structfield.operator)`operator: `[<code>Operator</code>](enum.Operator.md)

How the field compares with the value.

<a id="structfield.value"></a>

[§](#structfield.value)`value: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The value, or the array of values for `In` and `NotIn`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Filter"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

### `impl Clone for Filter`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

#### `fn clone(&self) -> Filter`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Filter"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

### `impl Debug for Filter`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Filter"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

### `impl PartialEq for Filter`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

#### `fn eq(&self, other: &Filter) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Filter"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#22)

### `impl StructuralPartialEq for Filter`
