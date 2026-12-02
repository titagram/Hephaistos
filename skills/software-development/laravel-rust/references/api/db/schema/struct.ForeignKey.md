> Laravel Rust 0.1.4 · `laravel::db::schema::ForeignKey` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.ForeignKey.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#86)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct ForeignKey 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#86)

``` rust
#[non_exhaustive]pub struct ForeignKey {
    pub name: Option<String>,
    pub columns: Vec<String>,
    pub foreign_schema: String,
    pub foreign_table: String,
    pub foreign_columns: Vec<String>,
    pub on_update: ReferentialAction,
    pub on_delete: ReferentialAction,
}
```

A foreign key that [`Schema::foreign_keys`](struct.Schema.md#method.foreign_keys "method laravel::db::schema::Schema::foreign_keys") returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The constraint’s name. SQLite doesn’t report one.

<a id="structfield.columns"></a>

[§](#structfield.columns)`columns: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The columns that reference another table, in order.

<a id="structfield.foreign_schema"></a>

[§](#structfield.foreign_schema)`foreign_schema: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The schema or database of the referenced table. On SQLite, it is the schema of the table that has the foreign key.

<a id="structfield.foreign_table"></a>

[§](#structfield.foreign_table)`foreign_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The referenced table.

<a id="structfield.foreign_columns"></a>

[§](#structfield.foreign_columns)`foreign_columns: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The referenced columns, in the same order as [`Self::columns`](#structfield.columns "field laravel::db::schema::ForeignKey::columns").

<a id="structfield.on_update"></a>

[§](#structfield.on_update)`on_update: `[<code>ReferentialAction</code>](enum.ReferentialAction.md)

What happens to a row when the row it references changes its key.

<a id="structfield.on_delete"></a>

[§](#structfield.on_delete)`on_delete: `[<code>ReferentialAction</code>](enum.ReferentialAction.md)

What happens to a row when the row it references is deleted.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ForeignKey"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

### `impl Clone for ForeignKey`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

#### `fn clone(&self) -> ForeignKey`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ForeignKey"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

### `impl Debug for ForeignKey`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ForeignKey"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

### `impl Eq for ForeignKey`

<a id="impl-PartialEq-for-ForeignKey"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

### `impl PartialEq for ForeignKey`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

#### `fn eq(&self, other: &ForeignKey) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ForeignKey"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#84)

### `impl StructuralPartialEq for ForeignKey`
