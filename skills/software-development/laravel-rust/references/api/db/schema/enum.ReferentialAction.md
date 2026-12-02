> Laravel Rust 0.1.4 · `laravel::db::schema::ReferentialAction` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/enum.ReferentialAction.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1402)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Enum ReferentialAction 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1402)

``` rust
pub enum ReferentialAction {
    Cascade,
    Restrict,
    SetNull,
    SetDefault,
    NoAction,
}
```

What a foreign key does to a row when the row it references is deleted or its key changes.

<a id="variants"></a>

## Variants

<a id="variant.Cascade"></a>

### Cascade

Delete the row, or change its key to match the new key.

<a id="variant.Restrict"></a>

### Restrict

Refuse the change.

<a id="variant.SetNull"></a>

### SetNull

Set the row’s key to NULL.

<a id="variant.SetDefault"></a>

### SetDefault

Set the row’s key to its default.

<a id="variant.NoAction"></a>

### NoAction

Refuse the change when the statement ends, unless the statement has restored the reference by then.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl Clone for ReferentialAction`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

#### `fn clone(&self) -> ReferentialAction`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl Copy for ReferentialAction`

<a id="impl-Debug-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl Debug for ReferentialAction`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl Eq for ReferentialAction`

<a id="impl-PartialEq-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl PartialEq for ReferentialAction`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

#### `fn eq(&self, other: &ReferentialAction) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ReferentialAction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1401)

### `impl StructuralPartialEq for ReferentialAction`
