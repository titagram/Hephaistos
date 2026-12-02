> Laravel Rust 0.1.4 · `laravel::db::schema::ColumnDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.ColumnDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#723)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct ColumnDefinition 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#723)

``` rust
pub struct ColumnDefinition { /* private fields */ }
```

One column that a blueprint adds, or changes with [`Self::change`](#method.change "method laravel::db::schema::ColumnDefinition::change"). Each modifier returns the column, so you may chain modifiers.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ColumnDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#761)

### `impl ColumnDefinition`

<a id="method.nullable"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#797)

#### `pub const fn nullable(&mut self) -> &mut ColumnDefinition`

Allow NULL in the column.

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#819)

#### `pub fn default(&mut self, value: impl IntoExpr) -> &mut ColumnDefinition`

Set the value that the column takes when an insert doesn’t set it.

A plain value, such as `0` or `"draft"`, becomes a literal default. An expression, such as `db::raw!("lower('ABC')")`, becomes an expression default.

``` rust
use laravel::db;

tx.schema().create("flights", |table| {
    table.string("status").default("scheduled");
    table.integer("seats").default(180);
    table.json("movies").default("[]");
    table.string("code").default(db::raw!("lower('ABC')"));
}).await?;
```

<a id="method.use_current"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#825)

#### `pub fn use_current(&mut self) -> &mut ColumnDefinition`

Default a date or time column to the current time when an insert doesn’t set it.

<a id="method.use_current_on_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#834)

#### `pub fn use_current_on_update(&mut self) -> &mut ColumnDefinition`

On MySQL and MariaDB, set a timestamp column to the current time whenever its row changes.

<a id="method.stored_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#844)

#### `pub fn stored_as(&mut self, expr: impl IntoExpr) -> &mut ColumnDefinition`

Compute the column’s value from `expr`, such as `col("price") * col("quantity")`, and store it in each row.

<a id="method.virtual_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#851)

#### `pub fn virtual_as(&mut self, expr: impl IntoExpr) -> &mut ColumnDefinition`

Compute the column’s value from `expr` each time the column is read. PostgreSQL supports virtual columns from version 18.

<a id="method.unsigned"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#858)

#### `pub fn unsigned(&mut self) -> &mut ColumnDefinition`

Make an integer column unsigned on MySQL and MariaDB. Other databases have no unsigned integers.

<a id="method.auto_increment"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#867)

#### `pub fn auto_increment(&mut self) -> &mut ColumnDefinition`

Make an integer column auto-incrementing, which also makes it the primary key.

<a id="method.starting_value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#876)

#### `pub const fn starting_value(&mut self, value: u64) -> &mut ColumnDefinition`

Set the first value of an auto-incrementing column, on PostgreSQL, MySQL, and MariaDB.

<a id="method.length"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#882)

#### `pub fn length(&mut self, length: u32) -> &mut ColumnDefinition`

Set the length of a `string`, `char`, or `binary` column.

<a id="method.fixed"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#901)

#### `pub fn fixed(&mut self) -> &mut ColumnDefinition`

On MySQL and MariaDB, store exactly [`length`](#method.length "method laravel::db::schema::ColumnDefinition::length") bytes of a binary column in every row, as `binary`, such as 16 bytes for a UUID.

``` rust
tx.schema().create("devices", |table| {
    table.binary("uuid").length(16).fixed();
}).await?;
```

<a id="method.precision"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#911)

#### `pub fn precision(&mut self, digits: u8) -> &mut ColumnDefinition`

Set the number of fractional digits of seconds that a date and time, time, or timestamp column keeps, up to 6. On a float column, set the number of bits of its mantissa instead.

<a id="method.comment"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#923)

#### `pub fn comment(&mut self, comment: impl Into<String>) -> &mut ColumnDefinition`

Set a comment on the column, on PostgreSQL, MySQL, and MariaDB.

<a id="method.charset"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#929)

#### `pub fn charset(&mut self, charset: impl Into<String>) -> &mut ColumnDefinition`

Set the MySQL or MariaDB character set of a text column.

<a id="method.collation"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#935)

#### `pub fn collation( &mut self, collation: impl Into<String>, ) -> &mut ColumnDefinition`

Set the collation of a text column, such as `utf8mb4_bin` on MySQL or `C` on PostgreSQL.

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#941)

#### `pub fn after(&mut self, column: impl Into<String>) -> &mut ColumnDefinition`

On MySQL and MariaDB, place the column after `column`.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#947)

#### `pub fn first(&mut self) -> &mut ColumnDefinition`

On MySQL and MariaDB, place the column first.

<a id="method.instant"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#965)

#### `pub const fn instant(&mut self) -> &mut ColumnDefinition`

On MySQL and MariaDB, add or change the column with `algorithm=instant`, which changes only the table’s metadata and doesn’t copy the table.

If the change can’t run instantly, the statement fails instead of copying the table. Other databases ignore this setting.

``` rust
tx.schema().alter("users", |table| {
    table.string("nickname").nullable().instant();
}).await?;
```

<a id="method.lock"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#972)

#### `pub const fn lock(&mut self, lock: Lock) -> &mut ColumnDefinition`

On MySQL and MariaDB, set the strongest [`Lock`](enum.Lock.md "enum laravel::db::schema::Lock") that the statement that adds or changes the column may take. Other databases ignore this setting.

<a id="method.invisible"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#978)

#### `pub const fn invisible(&mut self) -> &mut ColumnDefinition`

On MySQL and MariaDB, leave the column out of `select *`.

<a id="method.primary"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#984)

#### `pub fn primary(&mut self) -> &mut ColumnDefinition`

Make this column the primary key.

<a id="method.unique"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#990)

#### `pub fn unique(&mut self) -> &mut ColumnDefinition`

Add a unique index on this column.

<a id="method.index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#996)

#### `pub fn index(&mut self) -> &mut ColumnDefinition`

Add an index on this column. On a vector column, the index is a vector index.

<a id="method.full_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1006)

#### `pub fn full_text(&mut self) -> &mut ColumnDefinition`

Add a full-text index on this column.

<a id="method.spatial_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1012)

#### `pub fn spatial_index(&mut self) -> &mut ColumnDefinition`

Add a spatial index on this column.

<a id="method.change"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1029)

#### `pub const fn change(&mut self) -> &mut ColumnDefinition`

In \[`Schema::alter`\], replace the existing column of this name with this definition.

The new definition replaces the old one entirely, so list every modifier that the column should keep. The indexes on the column stay.

``` rust
tx.schema().alter("users", |table| {
    table.string("name").length(50).nullable().change();
}).await?;
```

<a id="method.using"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1036)

#### `pub fn using(&mut self, expr: impl IntoExpr) -> &mut ColumnDefinition`

On PostgreSQL, convert existing values with `expr` when [`Self::change`](#method.change "method laravel::db::schema::ColumnDefinition::change") changes the column’s type, such as `db::raw!("birthday::date")`.

<a id="method.constrained"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1043)

#### `pub fn constrained(&mut self) -> &mut ForeignKeyDefinition`

Add a foreign key that references the `id` column of the table that this column’s name points to. For example, `user_id` references `users`, and `author_id` references `authors`.

<a id="method.references"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1058)

#### `pub fn references( &mut self, table: impl Into<String>, ) -> &mut ForeignKeyDefinition`

Add a foreign key that references the `id` column of `table`.

``` rust
tx.schema().create("posts", |table| {
    table.foreign_id("author_id").nullable().references("users").null_on_delete();
}).await?;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ColumnDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#722)

### `impl Clone for ColumnDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#722)

#### `fn clone(&self) -> ColumnDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ColumnDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#722)

### `impl Debug for ColumnDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#722)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
