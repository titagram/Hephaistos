> Laravel Rust 0.1.4 · `laravel::db::Query` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Query.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#128)

[laravel](../index.md)::[db](index.md)

# Struct Query 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#128)

``` rust
pub struct Query<'c, DB>where
    DB: Backend,{ /* private fields */ }
```

A raw SQL query on a connection of one `SQLx` backend, or in a transaction it borrows.

Start one with [`Connection::query`](struct.Connection.md#method.query "method laravel::db::Connection::query") or [`Transaction::query`](struct.Transaction.md#method.query "method laravel::db::Transaction::query"), using the backend’s own placeholders. Nothing runs until you call one of the methods that execute it, which return `DB`’s native rows and results. Reads go to a read replica when the connection has one, unless a transaction, a sticky write, or [`use_write_connection`](#method.use_write_connection "method laravel::db::Query::use_write_connection") sends them to the writer. Writes and every `_returning` method use the writer.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#152)

### impl\<'c, DB\> [Query](struct.Query.md)\<'c, DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.bind"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#168)

#### `pub fn bind<'t, T>(self, value: T) -> Query<'c, DB>`

where T: [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'t, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>,

Bind `value` to the next placeholder with `SQLx`’s encoder for `DB`. Query listeners see its type but not its value. Bind user input this way instead of writing it into the SQL.

<a id="method.bind_visible"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#229)

#### `pub fn bind_visible<'t, T>(self, value: T) -> Query<'c, DB>`

where T: [Encode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Encode.html)\<'t, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\> + [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

Bind `value` to the next placeholder, and show its `Debug` output to query listeners and in errors. Never use this for passwords, tokens, or other secrets.

<a id="method.retry_on_lost_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#238)

#### `pub const fn retry_on_lost_connection(self) -> Query<'c, DB>`

Run the query once more, on a new connection, when the connection is lost while it runs.

Use it only for a query that’s safe to run twice, because the server may have run the first attempt before the connection broke. Queries in a transaction and cursors never run twice.

<a id="method.use_write_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#245)

#### `pub const fn use_write_connection(self) -> Query<'c, DB>`

Run this query on the writer, such as a `SELECT ... FOR UPDATE`. Writes and queries in a transaction always use the writer.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#352)

### impl\<'c, DB\> [Query](struct.Query.md)\<'c, DB\>

where DB: [Backend](trait.Backend.md), &'s mut \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Connection](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Connection): for\<'s\> [Executor](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Executor.html)\<'s, Database = DB\>, \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Arguments](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Arguments): [IntoArguments](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.IntoArguments.html)\<DB\>,

<a id="method.select"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#364)

#### `pub async fn select(self) -> Result<Vec<<DB as Database>::Row>, Error>`

Run the query as a read and return every row. It doesn’t count as a write for sticky reads, even when the SQL has side effects.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.select_one"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#388)

#### `pub async fn select_one(self) -> Result<Option<<DB as Database>::Row>, Error>`

Run the query as a read and return its first row, or `None` when it returns no rows.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.scalar"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#409)

#### `pub async fn scalar<T>(self) -> Result<Option<T>, Error>`

where T: for\<'r\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>, [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html): [ColumnIndex](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.ColumnIndex.html)\<\<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Row](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row)\>,

Run the query as a read and return its first row’s only column, or `None` when it returns no rows. Read a column that can be NULL as `Option<T>`.

``` rust
let count = connection.query("SELECT COUNT(*) FROM users").scalar::<i64>().await?.unwrap_or(0);
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the query’s error, or an error when the row has more than one column or its value doesn’t decode as `T`.

<a id="method.select_result_sets"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#437)

#### `pub async fn select_result_sets(self) -> Result<Vec<ResultSet<DB>>, Error>`

Run the query as a read and return every result set, such as from a stored procedure call. The result includes sets with no rows, such as a procedure’s final status.

It doesn’t count as a write for sticky reads, so call [`use_write_connection`](#method.use_write_connection "method laravel::db::Query::use_write_connection") first for a procedure that writes.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the query fails.

<a id="method.statement"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#453)

#### `pub async fn statement(self) -> Result<<DB as Database>::QueryResult, Error>`

Run a statement on the writer, such as DDL, and return its native result.

The statement counts as a write for sticky reads as soon as it starts, even when it changes no rows or fails.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the statement fails.

<a id="method.unprepared"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#466)

#### `pub async fn unprepared(self) -> Result<<DB as Database>::QueryResult, Error>`

Run SQL on the writer without preparing it, such as several statements separated by semicolons where the backend allows them. The query can’t have bindings. Once it succeeds, it counts as a write for sticky reads.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the query has bindings, a connection can’t be acquired, or the SQL fails.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#485)

#### `pub async fn insert(self) -> Result<<DB as Database>::QueryResult, Error>`

Run an insert on the writer and return its native result. Like [`Self::statement`](#method.statement "method laravel::db::Query::statement"), it counts as a write for sticky reads as soon as it starts.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails.

<a id="method.insert_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#509)

#### `pub async fn insert_returning( self, ) -> Result<Option<<DB as Database>::Row>, Error>`

Run an insert on the writer and return the first row its `RETURNING` clause returns, or `None`.

Write the `RETURNING` clause yourself. PostgreSQL, SQLite, and MariaDB support it, and MySQL doesn’t. Like [`Self::insert`](#method.insert "method laravel::db::Query::insert"), it counts as a write for sticky reads as soon as it starts.

``` rust
let user = connection
    .query("INSERT INTO users (name) VALUES (?) RETURNING id, name")
    .bind("Taylor")
    .insert_returning()
    .await?;
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails, such as on a database without `RETURNING`.

<a id="method.insert_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#520)

#### `pub async fn insert_returning_all( self, ) -> Result<Vec<<DB as Database>::Row>, Error>`

Run an insert on the writer and return every row its `RETURNING` clause returns. See [`Self::insert_returning`](#method.insert_returning "method laravel::db::Query::insert_returning").

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the insert fails.

<a id="method.update_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#534)

#### `pub async fn update_returning( self, ) -> Result<Option<<DB as Database>::Row>, Error>`

Run an update on the writer and return the first row its `RETURNING` clause returns, or `None`. The update runs to completion, and this method discards the other returned rows.

Write the `RETURNING` clause yourself. PostgreSQL and SQLite support it on updates. The update counts as a write for sticky reads only when it changes a row.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails, such as on a database without `RETURNING`.

<a id="method.update_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#545)

#### `pub async fn update_returning_all( self, ) -> Result<Vec<<DB as Database>::Row>, Error>`

Run an update on the writer and return every row its `RETURNING` clause returns. See [`Self::update_returning`](#method.update_returning "method laravel::db::Query::update_returning").

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails.

<a id="method.delete_returning"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#557)

#### `pub async fn delete_returning( self, ) -> Result<Option<<DB as Database>::Row>, Error>`

Run a delete on the writer and return the first row its `RETURNING` clause returns, or `None`. PostgreSQL, SQLite, and MariaDB support `RETURNING` on deletes. The delete counts as a write for sticky reads only when it removes a row.

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails, such as on a database without `RETURNING`.

<a id="method.delete_returning_all"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#568)

#### `pub async fn delete_returning_all( self, ) -> Result<Vec<<DB as Database>::Row>, Error>`

Run a delete on the writer and return every row its `RETURNING` clause returns. See [`Self::delete_returning`](#method.delete_returning "method laravel::db::Query::delete_returning").

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails.

<a id="method.insert_returning_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#619)

#### `pub async fn insert_returning_id(self) -> Result<Option<i64>, Error>`

where [i64](https://doc.rust-lang.org/nightly/std/primitive.i64.html): for\<'r\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>, [i32](https://doc.rust-lang.org/nightly/std/primitive.i32.html): for\<'r\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>, [i16](https://doc.rust-lang.org/nightly/std/primitive.i16.html): for\<'r\> [Decode](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Decode.html)\<'r, DB\> + [Type](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Type.html)\<DB\>, [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html): [ColumnIndex](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.ColumnIndex.html)\<\<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Row](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row)\>,

Run an insert on the writer and return the integer ID of the row it created.

On PostgreSQL and SQLite, add `RETURNING id` with exactly one integer column. On MySQL and MariaDB, leave it off, and the ID comes from the auto-increment column. `None` means the insert returned no row, or MySQL generated no ID. For UUIDs, other key types, or several columns, use [`Self::insert_returning`](#method.insert_returning "method laravel::db::Query::insert_returning").

``` rust
let id = connection
    .query("INSERT INTO users (name) VALUES (?) RETURNING id")
    .bind("Taylor")
    .insert_returning_id()
    .await?;
```

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Returns the insert’s error, or an error when it returns more than one column, a NULL or non-integer ID, or a MySQL ID above `i64::MAX`.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#664)

#### `pub async fn update(self) -> Result<u64, Error>`

Run an update on the writer and return the number of rows it affected. It counts as a write for sticky reads only when that number is above 0.

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the update fails.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#678)

#### `pub async fn delete(self) -> Result<u64, Error>`

Run a delete on the writer and return the number of rows it removed. It counts as a write for sticky reads only when that number is above 0.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Returns an error when a connection can’t be acquired, a value can’t be bound, or the delete fails.

<a id="method.each"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#800)

#### `pub async fn each<F, Fut>(self, callback: F) -> Result<(), Error>`

where F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)(\<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Row](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row)) -\> Fut, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\>,

Run the query as a read and call `callback` on each row in turn, without loading every row into memory.

Outside a transaction, the query keeps its pooled connection while the callback runs, and returns it when the rows end, an error stops them, or the future drops. Inside a transaction on PostgreSQL, the callback may run other queries in the transaction. [`Self::cursor`](#method.cursor "method laravel::db::Query::cursor") describes how each database reads rows in a transaction.

``` rust
use laravel::db::sqlx::Row;

connection
    .query("SELECT email FROM users")
    .each(|row| async move {
        let email: String = row.try_get("email")?;
        println!("{email}");

        Ok(())
    })
    .await?;
```

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Stops at the first acquisition, binding, query, or callback error and returns it.

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#831)

#### `pub fn cursor( self, ) -> Pin<Box<dyn Stream<Item = Result<<DB as Database>::Row, Error>> + Send + 'c>>`

Run the query as a read and return a stream of its rows, read as you poll it.

The stream runs in the application context and tracing span it was created in. It never runs the query twice, even with [`retry_on_lost_connection`](#method.retry_on_lost_connection "method laravel::db::Query::retry_on_lost_connection"). Query listeners see the query when its first rows arrive, so time spent between polls doesn’t count toward [`QueryInfo::elapsed`](struct.QueryInfo.md#structfield.elapsed "field laravel::db::QueryInfo::elapsed"). The stream yields an error once and then ends.

Outside a transaction, the cursor keeps one pooled connection until its rows end or it drops. Inside a transaction, it uses the transaction’s connection:

- PostgreSQL declares a server-side cursor and fetches 1000 rows at a time, leaving the connection free for other queries in the transaction between batches. The cursor reads the data as it was when the cursor opened, so it doesn’t see later writes.
- On MySQL and SQLite, and for PostgreSQL statements that can’t have a cursor, such as ones that write, the cursor holds the connection until it finishes or drops. Other queries in the transaction fail meanwhile, including ones from an [`each`](#method.each "method laravel::db::Query::each") callback. Read the rows with [`select`](#method.select "method laravel::db::Query::select") first, or page by key, such as `WHERE id > ? ORDER BY id LIMIT 1000`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#139)

### impl\<DB\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Query](struct.Query.md)\<'\_, DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#140)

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
