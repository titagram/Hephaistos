> Laravel Rust 0.1.4 · `laravel::db::AnyConnection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.AnyConnection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#132)

[laravel](../index.md)::[db](index.md)

# Enum AnyConnection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#132)

``` rust
#[non_exhaustive]pub enum AnyConnection {
    Postgres(Connection<Postgres>),
    MySql(Connection<MySql>),
    Sqlite(Connection<Sqlite>),
}
```

A handle to a connection on any enabled backend, chosen at run time from its configuration.

[`db::connection`](fn.connection.md "fn laravel::db::connection") and [`db::default_connection`](fn.default_connection.md "fn laravel::db::default_connection") return one. Its queries bind any [`Value`](enum.Value.md "enum laravel::db::Value") and return [`AnyRow`](enum.AnyRow.md "enum laravel::db::AnyRow")s. Clones share the connection’s pools, which open on the first query that needs them. Call [`typed`](#method.typed "method laravel::db::AnyConnection::typed") for a [`Connection`](struct.Connection.md "struct laravel::db::Connection") on one backend.

``` rust
let connection = laravel::db::default_connection()?;
let email = "taylor@example.com";

let user = laravel::db::query!(connection, "SELECT email FROM users WHERE email = {email}")
    .select_one()
    .await?;

if let Some(user) = user {
    let email: String = user.try_get("email")?;
}
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Postgres"></a>

### Postgres([Connection](struct.Connection.md)\<[Postgres](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Postgres.html)\>)

A managed PostgreSQL connection.

<a id="variant.MySql"></a>

### MySql([Connection](struct.Connection.md)\<[MySql](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.MySql.html)\>)

A managed MySQL connection.

<a id="variant.Sqlite"></a>

### Sqlite([Connection](struct.Connection.md)\<[Sqlite](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Sqlite.html)\>)

A managed SQLite connection.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#128)

### `impl AnyConnection`

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#142)

#### `pub fn table(&self, source: impl Into<Source>) -> Builder`

Start a [query builder](struct.Builder.md "struct laravel::db::Builder") on a table of this connection.

``` rust
use laravel::db::{self, col};

let signups = db::connection("reporting")?
    .table("events")
    .filter(col("kind").eq("signup"))
    .count()
    .await?;
```

<a id="impl-AnyConnection-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#151)

### `impl AnyConnection`

<a id="method.outside_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#175)

#### `pub fn outside_transaction(self) -> AnyConnection`

Return a handle whose queries don’t join a transaction open on this connection. See [`Connection::outside_transaction`](struct.Connection.md#method.outside_transaction "method laravel::db::Connection::outside_transaction").

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#197)

#### `pub fn name(&self) -> &str`

Return the name the connection is registered under, or `on-demand` for one from [`DatabaseManager::connect`](struct.DatabaseManager.md#method.connect "method laravel::db::DatabaseManager::connect").

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#203)

#### `pub fn driver(&self) -> Driver`

Return the connection’s SQL dialect, for SQL that differs between databases.

<a id="method.driver_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#209)

#### `pub const fn driver_name(&self) -> &'static str`

Return `SQLx`’s name for the backend, such as `PostgreSQL`, `MySQL`, or `SQLite`.

<a id="method.configuration"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#216)

#### `pub fn configuration(&self) -> &ConnectionConfig`

Return the configuration this handle was created with. It may hold credentials, so don’t log or serialize it.

<a id="method.typed"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#225)

#### `pub fn typed<DB>(&self) -> Result<Connection<DB>, Error>`

where DB: [Backend](trait.Backend.md),

Return a [`Connection`](struct.Connection.md "struct laravel::db::Connection") on the backend `DB` for the same connection, sharing its pools.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the connection uses another backend.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#235)

#### `pub fn query(&self, sql: impl SqlSafeStr) -> AnyQuery<'static>`

Start a raw SQL query with the backend’s own placeholders, `$1` on PostgreSQL and `?` on MySQL and SQLite. Bind a value for each with [`AnyQuery::bind`](enum.AnyQuery.md#method.bind "method laravel::db::AnyQuery::bind").

Prefer [`db::query!`](macro.query.md "macro laravel::db::query"), which writes the placeholders for you. See [`Connection::query`](struct.Connection.md#method.query "method laravel::db::Connection::query") for SQL built at run time.

<a id="method.begin"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#246)

#### `pub async fn begin(&self) -> Result<AnyTransaction<'static>, Error>`

Begin a transaction on this connection’s writer, which you commit or roll back yourself. See [`Connection::begin`](struct.Connection.md#method.begin "method laravel::db::Connection::begin").

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when a writer connection can’t be acquired, the database can’t begin the transaction, or a `before_starting_transaction` guard rejects it.

<a id="method.transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#273)

#### `pub async fn transaction<T, F>(&self, callback: F) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [AnyTransaction](enum.AnyTransaction.md)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>,

Run `callback` in a transaction on this connection, returning the callback’s value. The transaction commits when the callback returns `Ok`, and rolls back when it returns an error. See [`db::transaction`](fn.transaction.md "fn laravel::db::transaction").

``` rust
use laravel::db;

db::connection("reporting")?
    .transaction(async |tx| {
        db::query!(tx, "DELETE FROM daily_totals WHERE day < '2026-01-01'").delete().await?;

        Ok(())
    })
    .await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the callback’s error after rolling back. Also returns an error when the transaction can’t begin, commit, or roll back, or when [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit") work fails after the commit, as an [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError").

<a id="method.transaction_with_attempts"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#289)

#### `pub async fn transaction_with_attempts<T, F>( &self, attempts: u32, callback: F, ) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [AnyTransaction](enum.AnyTransaction.md)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Run `callback` in a transaction, and run it again from the start when the database cancels the transaction for a deadlock or serialization failure.

`attempts` counts the first attempt. To learn which errors retry, see [`Connection::transaction_with_attempts`](struct.Connection.md#method.transaction_with_attempts "method laravel::db::Connection::transaction_with_attempts").

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when `attempts` is 0, an error doesn’t retry, or the last attempt fails.

<a id="method.use_write_connection_when_reading"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#304)

#### `pub fn use_write_connection_when_reading(&self, value: bool) -> &AnyConnection`

Send this connection’s reads to the writer for the rest of the current request or command. See [`Connection::use_write_connection_when_reading`](struct.Connection.md#method.use_write_connection_when_reading "method laravel::db::Connection::use_write_connection_when_reading").

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context. Call a query’s `use_write_connection` there instead.

<a id="method.has_modified_records"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#312)

#### `pub fn has_modified_records(&self) -> bool`

Return whether a write on this connection has run in the current request or command. See [`Connection::has_modified_records`](struct.Connection.md#method.has_modified_records "method laravel::db::Connection::has_modified_records").

<a id="method.set_record_modification_state"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#323)

#### `pub fn set_record_modification_state(&self, value: bool)`

Set whether the current request or command has written to this connection. See [`Connection::set_record_modification_state`](struct.Connection.md#method.set_record_modification_state "method laravel::db::Connection::set_record_modification_state").

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context.

<a id="method.disconnect"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#328)

#### `pub fn disconnect(&self)`

Close the connection’s pools. See [`Connection::disconnect`](struct.Connection.md#method.disconnect "method laravel::db::Connection::disconnect").

<a id="method.close"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#334)

#### `pub async fn close(&self)`

Close the connection’s pools and wait until their checked-out connections are returned. See [`Connection::close`](struct.Connection.md#method.close "method laravel::db::Connection::close").

<a id="method.server_version"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#343)

#### `pub async fn server_version(&self) -> Result<String, Error>`

Return the writer’s version string. Each call runs a query.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the query fails, or the server returns no version.

<a id="method.escape"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#352)

#### `pub fn escape<'a>(&self, value: impl Into<Literal<'a>>) -> Result<SqlStr, Error>`

Write `value` as a SQL literal for this connection’s dialect. See [`Connection::escape`](struct.Connection.md#method.escape "method laravel::db::Connection::escape").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error for a NaN or infinite float, or text that contains a NUL character.

<a id="method.listen"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#357)

#### `pub fn listen(&self, callback: impl Fn(&QueryInfo) + Send + Sync + 'static)`

Call `callback` after each successful query on this connection. See [`db::listen`](fn.listen.md "fn laravel::db::listen").

<a id="method.before_executing"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#363)

#### `pub fn before_executing( &self, callback: impl Fn(&QueryInfo) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before every query on this connection. Returning an error stops the query. See [`DatabaseManager::before_executing`](struct.DatabaseManager.md#method.before_executing "method laravel::db::DatabaseManager::before_executing").

<a id="method.before_starting_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#369)

#### `pub fn before_starting_transaction( &self, callback: impl Fn(&str, usize) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before this connection begins a transaction or savepoint. See [`DatabaseManager::before_starting_transaction`](struct.DatabaseManager.md#method.before_starting_transaction "method laravel::db::DatabaseManager::before_starting_transaction").

<a id="impl-AnyConnection-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#48)

### `impl AnyConnection`

<a id="method.schema"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#62)

#### `pub fn schema(&self) -> Schema<'_>`

Return a [`Schema`](schema/struct.Schema.md "struct laravel::db::schema::Schema") that creates, changes, and inspects this connection’s tables. Each change commits when it runs.

``` rust
if !db.schema().has_table("flights").await? {
    db.schema().create("flights", |table| {
        table.id();
        table.string("name");
    }).await?;
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#130)

### `impl Clone for AnyConnection`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#130)

#### `fn clone(&self) -> AnyConnection`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#130)

### `impl Debug for AnyConnection`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#130)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CConnection%3CMySql%3E%3E-for-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

### `impl From<Connection<MySql>> for AnyConnection`

Available on **crate feature `database-mysql`** only.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

#### `fn from(value: Connection<MySql>) -> AnyConnection`

Converts to this type from the input type.

<a id="impl-From%3CConnection%3CPostgres%3E%3E-for-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

### `impl From<Connection<Postgres>> for AnyConnection`

Available on **crate feature `database-postgres`** only.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

#### `fn from(value: Connection<Postgres>) -> AnyConnection`

Converts to this type from the input type.

<a id="impl-From%3CConnection%3CSqlite%3E%3E-for-AnyConnection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

### `impl From<Connection<Sqlite>> for AnyConnection`

Available on **crate feature `database-sqlite`** only.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral.rs#144)

#### `fn from(value: Connection<Sqlite>) -> AnyConnection`

Converts to this type from the input type.
