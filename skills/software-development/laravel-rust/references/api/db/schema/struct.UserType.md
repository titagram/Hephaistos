> Laravel Rust 0.1.4 · `laravel::db::schema::UserType` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.UserType.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#107)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct UserType 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#107)

``` rust
#[non_exhaustive]pub struct UserType {
    pub name: String,
    pub schema: String,
    pub kind: TypeKind,
}
```

A user-defined PostgreSQL type that [`Schema::types`](struct.Schema.md#method.types "method laravel::db::schema::Schema::types") returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The type’s name.

<a id="structfield.schema"></a>

[§](#structfield.schema)`schema: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The schema the type is in.

<a id="structfield.kind"></a>

[§](#structfield.kind)`kind: `[<code>TypeKind</code>](enum.TypeKind.md)

The kind of type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-UserType"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

### `impl Clone for UserType`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

#### `fn clone(&self) -> UserType`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-UserType"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

### `impl Debug for UserType`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-UserType"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

### `impl Eq for UserType`

<a id="impl-PartialEq-for-UserType"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

### `impl PartialEq for UserType`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

#### `fn eq(&self, other: &UserType) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-UserType"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#105)

### `impl StructuralPartialEq for UserType`
