> Laravel Rust 0.1.4 · `laravel::model::Change` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Change.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#181)

[laravel](../index.md)::[model](index.md)

# Struct Change 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#181)

``` rust
pub struct Change {
    pub column: &'static str,
    pub old: Value<'static>,
    pub new: Value<'static>,
}
```

One column of [`Changes`](struct.Changes.md "struct laravel::model::Changes"), with its values as the database stores them.

<a id="fields"></a>

## Fields

<a id="structfield.column"></a>

[§](#structfield.column)`column: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The column’s name.

<a id="structfield.old"></a>

[§](#structfield.old)`old: `[<code>Value</code>](../db/enum.Value.md)`<'static>`

The value before the update.

<a id="structfield.new"></a>

[§](#structfield.new)`new: `[<code>Value</code>](../db/enum.Value.md)`<'static>`

The value the update writes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Change"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

### `impl Clone for Change`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

#### `fn clone(&self) -> Change`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Change"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

### `impl Debug for Change`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Change"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

### `impl PartialEq for Change`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

#### `fn eq(&self, other: &Change) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Change"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#180)

### `impl StructuralPartialEq for Change`
