> Laravel Rust 0.1.4 · `laravel::search::Sort` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Sort.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#57)

[laravel](../index.md)::[search](index.md)

# Struct Sort 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#57)

``` rust
pub struct Sort {
    pub field: String,
    pub descending: bool,
}
```

A search’s order by a field marked `#[search(sortable)]`.

<a id="fields"></a>

## Fields

<a id="structfield.field"></a>

[§](#structfield.field)`field: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The field’s column name.

<a id="structfield.descending"></a>

[§](#structfield.descending)`descending: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the largest values come first.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sort"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

### `impl Clone for Sort`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

#### `fn clone(&self) -> Sort`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sort"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

### `impl Debug for Sort`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Sort"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

### `impl Eq for Sort`

<a id="impl-PartialEq-for-Sort"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

### `impl PartialEq for Sort`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

#### `fn eq(&self, other: &Sort) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Sort"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/filter.rs#56)

### `impl StructuralPartialEq for Sort`
