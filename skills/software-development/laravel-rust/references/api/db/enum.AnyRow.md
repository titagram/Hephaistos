> Laravel Rust 0.1.4 · `laravel::db::AnyRow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.AnyRow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#144)

[laravel](../index.md)::[db](index.md)

# Enum AnyRow 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#144)

``` rust
#[non_exhaustive]pub enum AnyRow {
    Postgres(PgRow),
    MySql(MySqlRow),
    Sqlite(SqliteRow),
}
```

A row from a driver-neutral query. Each column decodes when you read it with [`try_get`](#method.try_get "method laravel::db::AnyRow::try_get").

For a column type [`Decode`](trait.Decode.md "trait laravel::db::Decode") doesn’t support, match the backend’s variant and read the native `SQLx` row.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Postgres"></a>

### Postgres([PgRow](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/postgres/struct.PgRow.html))

A native PostgreSQL row.

<a id="variant.MySql"></a>

### MySql([MySqlRow](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/mysql/struct.MySqlRow.html))

A native MySQL row.

<a id="variant.Sqlite"></a>

### Sqlite([SqliteRow](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/sqlite/struct.SqliteRow.html))

A native SQLite row.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AnyRow"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#190)

### `impl AnyRow`

<a id="method.try_get"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#198)

#### `pub fn try_get<'a, T>( &self, index: impl Into<ColumnIndex<'a>>, ) -> Result<T, Error>`

where T: [Decode](trait.Decode.md),

Read a column by name or zero-based position, decoded as `T`. Integers convert between widths only when the value fits.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the column is missing, it’s NULL and `T` isn’t an `Option`, its type doesn’t decode as `T`, or an integer doesn’t fit. The error names the column as you passed it.

<a id="method.len"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#225)

#### `pub fn len(&self) -> usize`

Return the number of columns.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#230)

#### `pub fn is_empty(&self) -> bool`

Return whether the row has no columns.

<a id="method.column_names"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#235)

#### `pub fn column_names(&self) -> Vec<&str>`

Return the column names in the order the query returned them.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AnyRow"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#142)

### `impl Debug for AnyRow`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#142)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CMySqlRow%3E-for-AnyRow"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

### `impl From<MySqlRow> for AnyRow`

Available on **crate feature `database-mysql`** only.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

#### `fn from(value: MySqlRow) -> AnyRow`

Converts to this type from the input type.

<a id="impl-From%3CPgRow%3E-for-AnyRow"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

### `impl From<PgRow> for AnyRow`

Available on **crate feature `database-postgres`** only.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

#### `fn from(value: PgRow) -> AnyRow`

Converts to this type from the input type.

<a id="impl-From%3CSqliteRow%3E-for-AnyRow"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

### `impl From<SqliteRow> for AnyRow`

Available on **crate feature `database-sqlite`** only.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#156)

#### `fn from(value: SqliteRow) -> AnyRow`

Converts to this type from the input type.
