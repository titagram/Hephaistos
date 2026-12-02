> Laravel Rust 0.1.4 · `laravel::db::schema::TypeKind` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/enum.TypeKind.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#119)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Enum TypeKind 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#119)

``` rust
#[non_exhaustive]pub enum TypeKind {
    Base,
    Composite,
    Domain,
    Enum,
    Range,
    Multirange,
}
```

What kind of type a [`UserType`](struct.UserType.md "struct laravel::db::schema::UserType") is.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Base"></a>

### Base

A type that an extension or C code defines.

<a id="variant.Composite"></a>

### Composite

A row type, from `create type .. as (..)`.

<a id="variant.Domain"></a>

### Domain

A type that adds constraints to another type, from `create domain`.

<a id="variant.Enum"></a>

### Enum

A list of labels, from `create type .. as enum (..)`.

<a id="variant.Range"></a>

### Range

A range type, from `create type .. as range (..)`.

<a id="variant.Multirange"></a>

### Multirange

The multirange that PostgreSQL 14 and later creates with each range type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl Clone for TypeKind`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

#### `fn clone(&self) -> TypeKind`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl Copy for TypeKind`

<a id="impl-Debug-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl Debug for TypeKind`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl Eq for TypeKind`

<a id="impl-PartialEq-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl PartialEq for TypeKind`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

#### `fn eq(&self, other: &TypeKind) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TypeKind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#117)

### `impl StructuralPartialEq for TypeKind`
