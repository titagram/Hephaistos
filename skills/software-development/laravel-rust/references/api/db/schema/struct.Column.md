> Laravel Rust 0.1.4 · `laravel::db::schema::Column` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Column.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#28)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Column 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#28)

``` rust
#[non_exhaustive]pub struct Column {
    pub name: String,
    pub type_name: String,
    pub nullable: bool,
    pub default: Option<String>,
    pub auto_increment: bool,
    pub comment: Option<String>,
}
```

A column that [`Schema::columns`](struct.Schema.md#method.columns "method laravel::db::schema::Schema::columns") returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The column’s name.

<a id="structfield.type_name"></a>

[§](#structfield.type_name)`type_name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The column’s type as the database names it, such as `character varying(255)` on PostgreSQL and `varchar(255)` on MySQL.

<a id="structfield.nullable"></a>

[§](#structfield.nullable)`nullable: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the column allows NULL.

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The column’s default, as the SQL that the database reports.

<a id="structfield.auto_increment"></a>

[§](#structfield.auto_increment)`auto_increment: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the database generates the column’s values from a sequence.

<a id="structfield.comment"></a>

[§](#structfield.comment)`comment: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The column’s comment, on PostgreSQL, MySQL, and MariaDB.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

### `impl Clone for Column`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

#### `fn clone(&self) -> Column`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

### `impl Debug for Column`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

### `impl Eq for Column`

<a id="impl-PartialEq-for-Column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

### `impl PartialEq for Column`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

#### `fn eq(&self, other: &Column) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#26)

### `impl StructuralPartialEq for Column`
