> Laravel Rust 0.1.4 · `laravel::db::AnyQueryResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.AnyQueryResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#628)

[laravel](../index.md)::[db](index.md)

# Enum AnyQueryResult 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#628)

``` rust
#[non_exhaustive]pub enum AnyQueryResult {
    Postgres(PgQueryResult),
    MySql(MySqlQueryResult),
    Sqlite(SqliteQueryResult),
}
```

The result of a write on a connection of any enabled backend: its affected-row count and last inserted ID.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Postgres"></a>

### Postgres([PgQueryResult](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/postgres/struct.PgQueryResult.html))

PostgreSQL completion metadata.

<a id="variant.MySql"></a>

### MySql([MySqlQueryResult](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/mysql/struct.MySqlQueryResult.html))

MySQL completion metadata.

<a id="variant.Sqlite"></a>

### Sqlite([SqliteQueryResult](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/sqlite/struct.SqliteQueryResult.html))

SQLite completion metadata.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AnyQueryResult"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#647)

### `impl AnyQueryResult`

<a id="method.rows_affected"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#650)

#### `pub fn rows_affected(&self) -> u64`

Return the number of rows the statement affected, as the database reports it.

<a id="method.last_insert_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#663)

#### `pub fn last_insert_id(&self) -> Result<Option<i64>, Error>`

Return the ID of the last row an insert created. Read it only from an insert’s result.

PostgreSQL returns `None`, so use `RETURNING` there. MySQL returns `None` when the insert generated no ID. SQLite returns the connection’s last inserted rowid, even when this statement inserted nothing.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error for a MySQL ID above `i64::MAX`. Match the `MySql` variant to read it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AnyQueryResult"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#626)

### `impl Debug for AnyQueryResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#626)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CMySqlQueryResult%3E-for-AnyQueryResult"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

### `impl From<MySqlQueryResult> for AnyQueryResult`

Available on **crate feature `database-mysql`** only.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

#### `fn from(value: MySqlQueryResult) -> AnyQueryResult`

Converts to this type from the input type.

<a id="impl-From%3CPgQueryResult%3E-for-AnyQueryResult"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

### `impl From<PgQueryResult> for AnyQueryResult`

Available on **crate feature `database-postgres`** only.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

#### `fn from(value: PgQueryResult) -> AnyQueryResult`

Converts to this type from the input type.

<a id="impl-From%3CSqliteQueryResult%3E-for-AnyQueryResult"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

### `impl From<SqliteQueryResult> for AnyQueryResult`

Available on **crate feature `database-sqlite`** only.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#640)

#### `fn from(value: SqliteQueryResult) -> AnyQueryResult`

Converts to this type from the input type.
