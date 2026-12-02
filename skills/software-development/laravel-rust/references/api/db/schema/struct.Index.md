> Laravel Rust 0.1.4 · `laravel::db::schema::Index` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#47)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Index 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#47)

``` rust
#[non_exhaustive]pub struct Index {
    pub name: String,
    pub columns: Vec<String>,
    pub unique: bool,
    pub primary: bool,
}
```

An index or a primary key that [`Schema::indexes`](struct.Schema.md#method.indexes "method laravel::db::schema::Schema::indexes") returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The index’s name. When a SQLite table’s key is its `integer primary key` column, the primary key is named `primary`.

<a id="structfield.columns"></a>

[§](#structfield.columns)`columns: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The indexed columns, in order. An index on expressions, such as a PostgreSQL full-text index, has no columns here.

<a id="structfield.unique"></a>

[§](#structfield.unique)`unique: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the index allows each value only once.

<a id="structfield.primary"></a>

[§](#structfield.primary)`primary: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the index is the table’s primary key.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

### `impl Clone for Index`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

#### `fn clone(&self) -> Index`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

### `impl Debug for Index`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

### `impl Eq for Index`

<a id="impl-PartialEq-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

### `impl PartialEq for Index`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

#### `fn eq(&self, other: &Index) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#45)

### `impl StructuralPartialEq for Index`
