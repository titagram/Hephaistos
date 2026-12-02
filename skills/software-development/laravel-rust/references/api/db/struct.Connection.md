> Laravel Rust 0.1.4 · `laravel::db::Connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#41)

[laravel](../index.md)::[db](index.md)

# Struct Connection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#41)

``` rust
pub struct Connection<DB>where
    DB: Backend,{ /* private fields */ }
```

A handle to a connection on one `SQLx` backend, such as `Connection<Postgres>`.

Get one with [`db::connection_for`](fn.connection_for.md "fn laravel::db::connection_for") or [`AnyConnection::typed`](enum.AnyConnection.md#method.typed "method laravel::db::AnyConnection::typed"). Its queries take `SQLx`’s native bindings and return `DB`’s own rows. Clones share the connection’s reader and writer pools, which open on the first query that needs them.

``` rust
use laravel::db::{self, sqlx::{Row, Sqlite}};

let connection = db::default_connection_for::<Sqlite>()?;

let users = connection
    .query("SELECT name FROM users WHERE active = ?")
    .bind(true)
    .select()
    .await?;

for user in users {
    let name: String = user.try_get("name")?;
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Connection%3CDB%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#54)

### impl\<DB\> [Connection](struct.Connection.md)\<DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.outside_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#105)

#### `pub const fn outside_transaction(self) -> Connection<DB>`

Return a handle whose queries don’t join a transaction open on this connection.

The queries run on another pooled connection, so they don’t see the transaction’s uncommitted rows, and the transaction’s rollback doesn’t undo them. Use this handle for a write that must survive a rollback, such as an audit entry, or a write that other processes must see while the transaction is open.

A query outside the transaction waits for rows the transaction has locked. On SQLite, every write waits for the transaction, because SQLite allows one writer at a time.

``` rust
use laravel::db;

db::transaction(async |tx| {
    let audit = db::default_connection()?.outside_transaction();

    audit.query("INSERT INTO audits (action) VALUES ('attempt')").insert().await?;
    db::query!(tx, "UPDATE accounts SET balance = balance - 10 WHERE id = 1").update().await?;

    Ok(())
})
.await?;
```

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#113)

#### `pub fn name(&self) -> &str`

Return the name the connection is registered under, or `on-demand` for one from [`DatabaseManager::connect`](struct.DatabaseManager.md#method.connect "method laravel::db::DatabaseManager::connect").

<a id="method.driver_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#119)

#### `pub const fn driver_name(&self) -> &'static str`

Return `SQLx`’s name for the backend, such as `PostgreSQL`, `MySQL`, or `SQLite`.

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#126)

#### `pub fn driver(&self) -> Driver`

Return the connection’s SQL dialect. MySQL and MariaDB share a backend, so a `Connection<MySql>` returns [`Driver::MariaDb`](enum.Driver.md#variant.MariaDb "variant laravel::db::Driver::MariaDb") when its configuration selects MariaDB.

<a id="method.configuration"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#134)

#### `pub fn configuration(&self) -> &ConnectionConfig`

Return the configuration this handle was created with. A later [`add_connection`](struct.DatabaseManager.md#method.add_connection "method laravel::db::DatabaseManager::add_connection") under the same name doesn’t change it. The configuration may hold credentials, so don’t log or serialize it.

<a id="method.acquire"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#172)

#### `pub async fn acquire(&self) -> Result<PoolConnection<DB>, Error>`

Check out a native `SQLx` connection from the writer’s pool. Queries on it skip query listeners and sticky-read tracking.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the configuration is invalid, the database can’t be reached, the pool’s acquire timeout passes, or the pool is closed. Inside a transaction open on this connection, it returns an error right away, because the native connection would work outside the transaction. Use [`Transaction::native`](struct.Transaction.md#method.native "method laravel::db::Transaction::native") there, or call this on [`outside_transaction`](#method.outside_transaction "method laravel::db::Connection::outside_transaction") for a connection beside it.

<a id="method.begin"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#282)

#### `pub async fn begin(&self) -> Result<Transaction<'static, DB>, Error>`

Begin a transaction on one writer connection, which you commit or roll back yourself.

Queries on this connection that don’t go through the transaction join it only while this task runs its [`scope`](struct.Transaction.md#method.scope "method laravel::db::Transaction::scope"). Inside a transaction already open on this connection, this method begins a savepoint, which commits with the outer transaction. Inside another connection’s transaction, it begins a separate transaction, whose after-commit work runs when that separate transaction commits. Dropping the returned future before it resolves discards the connection instead of returning it to the pool.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when a writer connection can’t be acquired, the database can’t begin the transaction, or a [`before_starting_transaction`](struct.DatabaseManager.md#method.before_starting_transaction "method laravel::db::DatabaseManager::before_starting_transaction") guard rejects it. Also returns an error when another task, such as the one that spawned this one, runs a transaction open on this connection.

<a id="method.transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#334)

#### `pub async fn transaction<T, F>(&self, callback: F) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [Transaction](struct.Transaction.md)\<'\_, DB\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>,

Run `callback` in a transaction on this connection’s writer, returning the callback’s value.

The transaction commits when the callback returns `Ok`, and rolls back when it returns an error. Queries on this connection that don’t go through `tx` join the transaction while the callback runs. Inside a transaction already open on this connection, the callback runs in a savepoint. Dropping the returned future before it finishes rolls the transaction back.

``` rust
connection
    .transaction(async |tx| {
        tx.query("UPDATE accounts SET balance = balance - ? WHERE id = ?")
            .bind(25_i64)
            .bind(1_i64)
            .update()
            .await?;

        tx.query("UPDATE accounts SET balance = balance + ? WHERE id = ?")
            .bind(25_i64)
            .bind(2_i64)
            .update()
            .await?;

        Ok(())
    })
    .await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the callback’s error after rolling back. Also returns an error when the transaction can’t begin, commit, or roll back, or when [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit") work fails after the commit, as an [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError").

<a id="method.transaction_with_attempts"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#384)

#### `pub async fn transaction_with_attempts<T, F>( &self, attempts: u32, callback: F, ) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [Transaction](struct.Transaction.md)\<'\_, DB\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\> + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

Run `callback` in a transaction, and run it again from the start when the database cancels the transaction for a deadlock, a serialization failure, or a lock it can’t get.

`attempts` counts the first attempt and must be at least 1. Each failed attempt rolls back and discards its after-commit work. The next attempt then calls a fresh clone of `callback` right away, without a delay.

A deadlock aborts the whole transaction, so only the outermost transaction can retry. Inside a transaction already open on this connection, the callback runs once in a savepoint. Inside another connection’s transaction, retries still work, because this transaction commits on its own.

These errors retry:

- PostgreSQL serialization failures and deadlocks, `40001` and `40P01`.
- MySQL and MariaDB deadlocks, lock wait timeouts, and rows changed since a consistent read, `1213`, `1205`, and `1020`.
- SQLite’s `BUSY` and `LOCKED` errors.

Constraint violations, lost connections, and the callback’s own errors don’t retry.

``` rust
connection
    .transaction_with_attempts(3, async |tx| {
        tx.query("UPDATE accounts SET balance = balance + 1 WHERE id = ?")
            .bind(1_i64)
            .update()
            .await?;

        Ok(())
    })
    .await?;
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when `attempts` is 0, an error doesn’t retry, the last attempt fails, or a rollback fails. A commit that succeeded never retries, even when its after-commit work fails. Keep side effects that can’t run twice out of `callback`, or register them with [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit").

<a id="method.use_write_connection_when_reading"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#402)

#### `pub fn use_write_connection_when_reading(&self, value: bool) -> &Connection<DB>`

Send this connection’s reads to the writer for the rest of the current request or command. Returns `self` for chaining.

Passing `false` removes the override, but sticky writes and open transactions still send reads to the writer.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context. Call a query’s `use_write_connection` there instead.

<a id="method.has_modified_records"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#413)

#### `pub fn has_modified_records(&self) -> bool`

Return whether a write on this connection has run in the current request or command, which sends later reads to the writer when the connection is `sticky`. Returns `false` outside an application context.

<a id="method.set_record_modification_state"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#426)

#### `pub fn set_record_modification_state(&self, value: bool)`

Set whether the current request or command has written to this connection. Pass `true` after a native `SQLx` write, so sticky reads see it, or `false` to send reads to replicas again.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context.

<a id="method.disconnect"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#436)

#### `pub fn disconnect(&self)`

Close the connection’s reader and writer pools.

Every handle opens new pools on its next query, and connections already checked out, such as an open transaction’s, may finish. Read routing state doesn’t change.

<a id="method.close"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#444)

#### `pub async fn close(&self)`

Close the connection’s pools and wait until their checked-out connections are returned.

Afterward, queries through every handle fail until a call to [`disconnect`](#method.disconnect "method laravel::db::Connection::disconnect") lets them open new pools.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#455)

#### `pub fn query(&self, sql: impl SqlSafeStr) -> Query<'static, DB>`

Start a raw SQL query with the backend’s own placeholders, `$1` on PostgreSQL and `?` on MySQL and SQLite. Bind a value for each with [`Query::bind`](struct.Query.md#method.bind "method laravel::db::Query::bind").

The method that runs the query decides whether it reads from a replica or the writer. Wrap SQL built at run time in [`AssertSqlSafe`](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.AssertSqlSafe.html "struct laravel::db::sqlx::AssertSqlSafe"), and never build it from user input. Prefer [`db::query!`](macro.query.md "macro laravel::db::query"), which writes the placeholders for you.

<a id="method.server_version"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#464)

#### `pub async fn server_version(&self) -> Result<String, Error>`

where &'s mut \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Connection](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Connection): for\<'s\> [Executor](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Executor.html)\<'s, Database = DB\>, \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Arguments](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Arguments): [IntoArguments](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.IntoArguments.html)\<DB\>, [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html): for\<'r\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>, [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html): [ColumnIndex](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.ColumnIndex.html)\<\<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Row](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row)\>,

Return the writer’s version string, such as `8.4.3` on MySQL. Each call runs a query.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the query fails, or the server returns no version.

<a id="impl-Connection%3CDB%3E-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#238)

### impl\<DB\> [Connection](struct.Connection.md)\<DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.before_starting_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#241)

#### `pub fn before_starting_transaction( &self, callback: impl Fn(&str, usize) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before this connection begins a transaction or savepoint. See [`DatabaseManager::before_starting_transaction`](struct.DatabaseManager.md#method.before_starting_transaction "method laravel::db::DatabaseManager::before_starting_transaction").

<a id="method.listen"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#246)

#### `pub fn listen(&self, callback: impl Fn(&QueryInfo) + Send + Sync + 'static)`

Call `callback` after each successful query on this connection. See [`db::listen`](fn.listen.md "fn laravel::db::listen").

<a id="method.before_executing"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#252)

#### `pub fn before_executing( &self, callback: impl Fn(&QueryInfo) -> Result<(), Error> + Send + Sync + 'static, )`

Call `callback` before every query on this connection. See [`DatabaseManager::before_executing`](struct.DatabaseManager.md#method.before_executing "method laravel::db::DatabaseManager::before_executing").

<a id="impl-Connection%3CDB%3E-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#72)

### impl\<DB\> [Connection](struct.Connection.md)\<DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.escape"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#93)

#### `pub fn escape<'a>(&self, value: impl Into<Literal<'a>>) -> Result<SqlStr, Error>`

Write `value` as a SQL literal in this connection’s dialect, for SQL that can’t take a parameter, such as a column default in DDL.

This method escapes values, not identifiers, and it doesn’t open a connection. Bind values instead wherever SQL accepts a parameter. MySQL text becomes a UTF-8 hex literal and PostgreSQL text becomes an `E'...'` string, so the result doesn’t depend on the server’s escaping settings.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error for a NaN or infinite float, or text that contains a NUL character. Escape arbitrary bytes as binary instead.

``` rust
let literal = connection.escape("O'Reilly")?;
assert_eq!(literal.as_str(), "'O''Reilly'");
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Connection%3CDB%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#483)

### impl\<DB\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Connection](struct.Connection.md)\<DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#484)

#### `fn clone(&self) -> Connection<DB>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Connection%3CDB%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#493)

### impl\<DB\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Connection](struct.Connection.md)\<DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/connection.rs#494)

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
