> Laravel Rust 0.1.4 · `laravel::db::AnyQuery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.AnyQuery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#154)

[laravel](../index.md)::[db](index.md)

# Enum AnyQuery 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#154)

``` rust
#[non_exhaustive]pub enum AnyQuery<'c> {
    Postgres(Query<'c, Postgres>),
    MySql(Query<'c, MySql>),
    Sqlite(Query<'c, Sqlite>),
}
```

A raw SQL query on a connection of any enabled backend, from [`db::query!`](macro.query.md "macro laravel::db::query") or [`AnyConnection::query`](enum.AnyConnection.md#method.query "method laravel::db::AnyConnection::query").

Nothing runs until you call one of the methods that execute it. Reads, such as [`select`](#method.select "method laravel::db::AnyQuery::select"), go to a read replica when the connection has one, unless a transaction, a sticky write, or [`use_write_connection`](#method.use_write_connection "method laravel::db::AnyQuery::use_write_connection") sends them to the writer. Writes, such as [`insert`](#method.insert "method laravel::db::AnyQuery::insert"), and every `_returning` method use the writer.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Postgres"></a>

### Postgres([Query](struct.Query.md)\<'c, [Postgres](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Postgres.html)\>)

A managed PostgreSQL query.

<a id="variant.MySql"></a>

### MySql([Query](struct.Query.md)\<'c, [MySql](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.MySql.html)\>)

A managed MySQL query.

<a id="variant.Sqlite"></a>

### Sqlite([Query](struct.Query.md)\<'c, [Sqlite](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Sqlite.html)\>)

A managed SQLite query.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#177)

### impl\<'c\> [AnyQuery](enum.AnyQuery.md)\<'c\>

<a id="method.bind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#182)

#### `pub fn bind<'a>(self, value: impl Into<Value<'a>>) -> AnyQuery<'c>`

Bind `value` to the next placeholder.

This method encodes the value right away, so the query doesn’t keep borrowing it. Query listeners see the value’s type but not the value itself.

<a id="method.bind_visible"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#189)

#### `pub fn bind_visible<'a>(self, value: impl Into<Value<'a>>) -> AnyQuery<'c>`

Bind `value` to the next placeholder, and show its value to query listeners and in errors. Never use this for passwords, tokens, or other secrets.

<a id="method.use_write_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#226)

#### `pub fn use_write_connection(self) -> AnyQuery<'c>`

Run this query on the writer, such as a `SELECT ... FOR UPDATE`. Writes and queries in a transaction always use the writer.

<a id="method.retry_on_lost_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#232)

#### `pub fn retry_on_lost_connection(self) -> AnyQuery<'c>`

Run the query once more when the connection is lost while it runs. See [`Query::retry_on_lost_connection`](struct.Query.md#method.retry_on_lost_connection "method laravel::db::Query::retry_on_lost_connection").

<a id="method.select"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#242)

#### `pub async fn select(self) -> Result<Vec<AnyRow>, Error>`

Run the query as a read and return every row.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.select_one"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#256)

#### `pub async fn select_one(self) -> Result<Option<AnyRow>, Error>`

Run the query as a read and return its first row, or `None` when it returns no rows.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.select_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#275)

#### `pub async fn select_as<T>(self) -> Result<Vec<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run the query as a read and map every row into `T`.

``` rust
#[derive(laravel::db::FromRow)]
struct User { id: i64, name: String }

let users = connection.query("SELECT id, name FROM users").select_as::<User>().await?;
let ids = connection.query("SELECT id FROM users").select_as::<i64>().await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the query’s error, or the first row that fails to map.

<a id="method.select_one_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#286)

#### `pub async fn select_one_as<T>(self) -> Result<Option<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run the query as a read and map its first row into `T`, or return `None` when it returns no rows. See [`Self::select_as`](#method.select_as "method laravel::db::AnyQuery::select_as") for an example.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns the query’s error, or the row’s mapping error.

<a id="method.scalar"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#304)

#### `pub async fn scalar<T>(self) -> Result<Option<T>, Error>`

where T: [Decode](trait.Decode.md),

Run the query as a read and return its first row’s only column, or `None` when it returns no rows. Read a column that can be NULL as `Option<T>`, so `Some(None)` is a NULL.

``` rust
let count = laravel::db::query!("SELECT COUNT(*) FROM users").scalar::<i64>().await?.unwrap_or(0);
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns the query’s error, or an error when the row has more than one column or its value doesn’t decode as `T`.

<a id="method.statement"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#317)

#### `pub async fn statement(self) -> Result<AnyQueryResult, Error>`

Run a statement on the writer, such as DDL, and return its result.

The statement counts as a write for sticky reads, even when it changes no rows. See [`Query::statement`](struct.Query.md#method.statement "method laravel::db::Query::statement").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the statement fails.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#328)

#### `pub async fn insert(self) -> Result<AnyQueryResult, Error>`

Run an insert on the writer and return its result, which holds the affected-row count and, on MySQL and SQLite, the last inserted ID.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails.

<a id="method.insert_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#351)

#### `pub async fn insert_returning(self) -> Result<Option<AnyRow>, Error>`

Run an insert on the writer and return the first row its `RETURNING` clause returns, or `None`.

Write the `RETURNING` clause yourself. PostgreSQL, SQLite, and MariaDB support it, and MySQL doesn’t.

``` rust
let name = "Taylor";

let user = laravel::db::query!("INSERT INTO users (name) VALUES ({name}) RETURNING id, name")
    .insert_returning()
    .await?;
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails, such as on a database without `RETURNING`.

<a id="method.insert_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#362)

#### `pub async fn insert_returning_all(self) -> Result<Vec<AnyRow>, Error>`

Run an insert on the writer and return every row its `RETURNING` clause returns. See [`Self::insert_returning`](#method.insert_returning "method laravel::db::AnyQuery::insert_returning").

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails.

<a id="method.insert_returning_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#390)

#### `pub async fn insert_returning_as<T>(self) -> Result<Option<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run an insert on the writer and map the first row its `RETURNING` clause returns into `T`, or return `None`.

Mapping happens after the insert, so a mapping error doesn’t undo it. Run the insert in a transaction when a failure must roll it back.

``` rust
use laravel::db;

#[derive(db::FromRow)]
struct User { id: i64, name: String }

let name = "Taylor";

let user = db::query!("INSERT INTO users (name) VALUES ({name}) RETURNING id, name")
    .insert_returning_as::<User>()
    .await?;
```

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Returns the insert’s error, or the row’s mapping error.

<a id="method.insert_returning_all_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#401)

#### `pub async fn insert_returning_all_as<T>(self) -> Result<Vec<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run an insert on the writer and map every row its `RETURNING` clause returns into `T`. See [`Self::insert_returning_as`](#method.insert_returning_as "method laravel::db::AnyQuery::insert_returning_as").

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Returns the insert’s error, or the first row that fails to map, after the insert ran.

<a id="method.update_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#416)

#### `pub async fn update_returning(self) -> Result<Option<AnyRow>, Error>`

Run an update on the writer and return the first row its `RETURNING` clause returns, or `None`. The update runs to completion, and this method discards the other returned rows.

Write the `RETURNING` clause yourself. PostgreSQL and SQLite support it on updates. The update counts as a write for sticky reads only when it changes a row.

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails, such as on a database without `RETURNING`.

<a id="method.update_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#427)

#### `pub async fn update_returning_all(self) -> Result<Vec<AnyRow>, Error>`

Run an update on the writer and return every row its `RETURNING` clause returns. See [`Self::update_returning`](#method.update_returning "method laravel::db::AnyQuery::update_returning").

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails.

<a id="method.update_returning_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#438)

#### `pub async fn update_returning_as<T>(self) -> Result<Option<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run an update on the writer and map the first row its `RETURNING` clause returns into `T`, or return `None`. See [`Self::update_returning`](#method.update_returning "method laravel::db::AnyQuery::update_returning").

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Returns the update’s error, or the row’s mapping error. A mapping error doesn’t undo the update.

<a id="method.update_returning_all_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#449)

#### `pub async fn update_returning_all_as<T>(self) -> Result<Vec<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run an update on the writer and map every row its `RETURNING` clause returns into `T`. See [`Self::update_returning`](#method.update_returning "method laravel::db::AnyQuery::update_returning").

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Returns the update’s error, or the first row that fails to map, after the update ran.

<a id="method.delete_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#462)

#### `pub async fn delete_returning(self) -> Result<Option<AnyRow>, Error>`

Run a delete on the writer and return the first row its `RETURNING` clause returns, or `None`. PostgreSQL, SQLite, and MariaDB support `RETURNING` on deletes. The delete counts as a write for sticky reads only when it removes a row.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails, such as on a database without `RETURNING`.

<a id="method.delete_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#473)

#### `pub async fn delete_returning_all(self) -> Result<Vec<AnyRow>, Error>`

Run a delete on the writer and return every row its `RETURNING` clause returns. See [`Self::delete_returning`](#method.delete_returning "method laravel::db::AnyQuery::delete_returning").

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails.

<a id="method.delete_returning_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#484)

#### `pub async fn delete_returning_as<T>(self) -> Result<Option<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run a delete on the writer and map the first row its `RETURNING` clause returns into `T`, or return `None`. See [`Self::delete_returning`](#method.delete_returning "method laravel::db::AnyQuery::delete_returning").

<a id="errors-17"></a>

##### [§](#errors-17)Errors

Returns the delete’s error, or the row’s mapping error. A mapping error doesn’t undo the delete.

<a id="method.delete_returning_all_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#495)

#### `pub async fn delete_returning_all_as<T>(self) -> Result<Vec<T>, Error>`

where T: [FromRow](trait.FromRow.md),

Run a delete on the writer and map every row its `RETURNING` clause returns into `T`. See [`Self::delete_returning`](#method.delete_returning "method laravel::db::AnyQuery::delete_returning").

<a id="errors-18"></a>

##### [§](#errors-18)Errors

Returns the delete’s error, or the first row that fails to map, after the delete ran.

<a id="method.insert_returning_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#521)

#### `pub async fn insert_returning_id(self) -> Result<Option<i64>, Error>`

Run an insert on the writer and return the integer ID of the row it created.

On PostgreSQL and SQLite, add `RETURNING id` with exactly one integer column. On MySQL and MariaDB, leave it off, and the ID comes from the auto-increment column. `None` means the insert returned no row, or MySQL generated no ID. For UUIDs, other key types, or several columns, use [`Self::insert_returning`](#method.insert_returning "method laravel::db::AnyQuery::insert_returning").

``` rust
let name = "Taylor";

let id = laravel::db::query!("INSERT INTO users (name) VALUES ({name}) RETURNING id")
    .insert_returning_id()
    .await?;
```

<a id="errors-19"></a>

##### [§](#errors-19)Errors

Returns the insert’s error, or an error when it returns more than one column, a NULL or non-integer ID, or a MySQL ID above `i64::MAX`.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#532)

#### `pub async fn update(self) -> Result<u64, Error>`

Run an update on the writer and return the number of rows it affected. It counts as a write for sticky reads only when that number is above 0.

<a id="errors-20"></a>

##### [§](#errors-20)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#543)

#### `pub async fn delete(self) -> Result<u64, Error>`

Run a delete on the writer and return the number of rows it removed. It counts as a write for sticky reads only when that number is above 0.

<a id="errors-21"></a>

##### [§](#errors-21)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails.

<a id="method.unprepared"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#554)

#### `pub async fn unprepared(self) -> Result<AnyQueryResult, Error>`

Run SQL on the writer without preparing it, such as several statements separated by semicolons. The query can’t have bindings.

<a id="errors-22"></a>

##### [§](#errors-22)Errors

Returns an error when the query has bindings, a connection can’t be acquired, or the SQL fails.

<a id="method.select_result_sets"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#566)

#### `pub async fn select_result_sets(self) -> Result<Vec<AnyResultSet>, Error>`

Run the query as a read and return every result set, such as from a stored procedure that returns several. It doesn’t count as a write for sticky reads, so call [`use_write_connection`](#method.use_write_connection "method laravel::db::AnyQuery::use_write_connection") first for a procedure that writes.

<a id="errors-23"></a>

##### [§](#errors-23)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#576)

#### `pub fn cursor( self, ) -> Pin<Box<dyn Stream<Item = Result<AnyRow, Error>> + Send + 'c>>`

Run the query as a read and return a stream of its rows, read as you poll it. See [`Query::cursor`](struct.Query.md#method.cursor "method laravel::db::Query::cursor") for how it holds its connection. The stream yields an error once and then ends.

<a id="method.cursor_as"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#582)

#### `pub fn cursor_as<T>( self, ) -> Pin<Box<dyn Stream<Item = Result<T, Error>> + Send + 'c>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'c,

Run the query as a read and return a stream of its rows mapped into `T`. The stream ends after its first query or mapping error. See [`Self::cursor`](#method.cursor "method laravel::db::AnyQuery::cursor").

<a id="method.each"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#610)

#### `pub async fn each<F, Fut>(self, callback: F) -> Result<(), Error>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)([AnyRow](enum.AnyRow.md)) -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\>,

Run the query as a read and call `callback` on each row in turn, without loading every row into memory. The query holds its connection while the callback runs.

``` rust
laravel::db::query!("SELECT email FROM subscribers")
    .each(async |row| {
        let email: String = row.try_get("email")?;

        Ok(())
    })
    .await?;
```

<a id="errors-24"></a>

##### [§](#errors-24)Errors

Stops at the first query, decoding, or callback error and returns it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#151)

### impl\<'c\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [AnyQuery](enum.AnyQuery.md)\<'c\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#151)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Query](struct.Query.md)\<'c, [MySql](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.MySql.html)\>\> for [AnyQuery](enum.AnyQuery.md)\<'c\>

Available on **crate feature `database-mysql`** only.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

#### `fn from(value: Query<'c, MySql>) -> AnyQuery<'c>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Query](struct.Query.md)\<'c, [Postgres](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Postgres.html)\>\> for [AnyQuery](enum.AnyQuery.md)\<'c\>

Available on **crate feature `database-postgres`** only.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

#### `fn from(value: Query<'c, Postgres>) -> AnyQuery<'c>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Query](struct.Query.md)\<'c, [Sqlite](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Sqlite.html)\>\> for [AnyQuery](enum.AnyQuery.md)\<'c\>

Available on **crate feature `database-sqlite`** only.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#170)

#### `fn from(value: Query<'c, Sqlite>) -> AnyQuery<'c>`

Converts to this type from the input type.
