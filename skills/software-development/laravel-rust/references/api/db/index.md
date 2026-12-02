> Laravel Rust 0.1.4 · `laravel::db` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/db/mod.rs#1)

[laravel](../index.md)

# Module db 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/db/mod.rs#1)

Database connections, raw SQL, and transactions.

Most handlers read or write a few rows. This module runs that SQL on the connections your database configuration defines. [`query!`](macro.query.md "macro laravel::db::query") binds the Rust values it captures as query parameters, [`table`](fn.table.md "fn laravel::db::table") starts a [query builder](struct.Builder.md "struct laravel::db::Builder"), and [`transaction`](fn.transaction.md "fn laravel::db::transaction") runs writes that must succeed or fail together. Each connection opens its pool on the first query, and a connection with read replicas sends reads to them. To learn how to configure connections and write common queries, check out the [database guide](../../manual/database.md).

``` rust
use laravel::db;

let active = true;
let users = db::query!("SELECT id, name FROM users WHERE active = {active}")
    .select()
    .await?;

for user in users {
    let name: String = user.try_get("name")?;
}

db::transaction(async |tx| {
    db::query!(tx, "UPDATE accounts SET balance = balance - 25 WHERE id = 1").update().await?;
    db::query!(tx, "UPDATE accounts SET balance = balance + 25 WHERE id = 2").update().await?;

    Ok(())
})
.await?;
```

[`default_connection`](fn.default_connection.md "fn laravel::db::default_connection") and [`connection`](fn.connection.md "fn laravel::db::connection") return an [`AnyConnection`](enum.AnyConnection.md "enum laravel::db::AnyConnection"), which works with every enabled driver. [`connection_for`](fn.connection_for.md "fn laravel::db::connection_for") returns a [`Connection`](struct.Connection.md "struct laravel::db::Connection") for one `SQLx` backend, for code that needs the native driver.

<a id="modules"></a>

## Modules

[schema](schema/index.md)  
Create, change, and inspect tables without writing SQL for each database.

[sqlx](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/index.html)  
The `SQLx` crate, re-exported so applications use the same version and driver types as the framework. The async SQL toolkit for Rust, built with ❤️ by [the LaunchBadge team](https://www.launchbadge.com).

<a id="macros"></a>

## Macros

[migrations](macro.migrations.md)  
Compile a directory of migrations into the binary, returning [`Migrations`](struct.Migrations.md "struct laravel::db::Migrations").

[query](macro.query.md)  
Build a raw SQL query that binds the values it captures, returning an [`AnyQuery`](enum.AnyQuery.md "enum laravel::db::AnyQuery") or [`Query`](struct.Query.md "struct laravel::db::Query").

[raw](macro.raw.md)  
Write SQL that the query builder doesn’t model, binding captured values.

[schema](macro.schema.md)  
Compile a directory’s schema dumps into the binary, returning [`SchemaDumps`](struct.SchemaDumps.md "struct laravel::db::SchemaDumps").

<a id="structs"></a>

## Structs

[AfterCommitError](struct.AfterCommitError.md)  
The error a transaction returns when it committed, but work registered with [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit") failed afterward.

[AnyResultSet](struct.AnyResultSet.md)  
One result set from [`AnyQuery::select_result_sets`](enum.AnyQuery.md#method.select_result_sets "method laravel::db::AnyQuery::select_result_sets"), including sets with no rows.

[Binding](struct.Binding.md)  
A bound value as query listeners see it.

[Builder](struct.Builder.md)  
A query you build clause by clause and run with a method such as [`get`](struct.Builder.md#method.get "method laravel::db::Builder::get"), [`first`](struct.Builder.md#method.first "method laravel::db::Builder::first"), or [`update`](struct.Builder.md#method.update "method laravel::db::Builder::update").

[Condition](struct.Condition.md)  
A condition that rows must meet.

[Connection](struct.Connection.md)  
A handle to a connection on one `SQLx` backend, such as `Connection<Postgres>`.

[DatabaseManager](struct.DatabaseManager.md)  
The application’s registered connections and its default connection name.

[EncodedJson](struct.EncodedJson.md)  
The JSON that a [`Value::Json`](enum.Value.md#variant.Json "variant laravel::db::Value::Json") binds, or the error from serializing it. The query returns that error when it executes.

[Expr](struct.Expr.md)  
A SQL expression, which may be a column, a bound value, arithmetic, a function, an aggregate, a subquery, or raw SQL.

[Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)  
A wrapper that binds any serializable value as JSON and decodes a JSON column into any deserializable type.

[Migrations](struct.Migrations.md)  
The migrations that an application runs, in name order.

[MultipleRecordsFound](struct.MultipleRecordsFound.md)  
The error a query returns when it needs exactly one row and several rows match, such as [`Builder::sole`](struct.Builder.md#method.sole "method laravel::db::Builder::sole").

[Order](struct.Order.md)  
One item of an `order by`, which is either a column name in ascending order or an expression with a direction.

[Query](struct.Query.md)  
A raw SQL query on a connection of one `SQLx` backend, or in a transaction it borrows.

[QueryError](struct.QueryError.md)  
The context of a failed query: the database’s reason and the query that failed.

[QueryInfo](struct.QueryInfo.md)  
Details about a query that ran, which query listeners receive.

[Raw](struct.Raw.md)  
Raw SQL with its bound values, which [`db::raw!`](macro.raw.md "macro laravel::db::raw") returns.

[RecordNotFound](struct.RecordNotFound.md)  
The error a query returns when it needs a row and no row matches, such as [`Builder::sole`](struct.Builder.md#method.sole "method laravel::db::Builder::sole").

[ResultSet](struct.ResultSet.md)  
One result set from [`Query::select_result_sets`](struct.Query.md#method.select_result_sets "method laravel::db::Query::select_result_sets"), including sets with no rows.

[SchemaDumps](struct.SchemaDumps.md)  
The schema dumps compiled into the application, one per connection, built by [`schema!`](macro.schema.md).

[Search](struct.Search.md)  
A full-text search that [`search`](fn.search.md "fn laravel::db::search") returns. Its methods choose how the database reads the terms.

[Selection](struct.Selection.md)  
One item of a select list. A string names a column and may give it an alias, such as `"users.name as author"`.

[Source](struct.Source.md)  
A table that a query reads from or joins. It may be a table name with an optional alias, such as `"users as u"`, a subquery from [`sub`](fn.sub.md "fn laravel::db::sub"), or raw SQL. A query from [`union`](fn.union.md "fn laravel::db::union") reads from the rows of its queries.

[Sql](struct.Sql.md)  
The SQL text of a query and its bindings in placeholder order, which [`Builder::to_sql`](struct.Builder.md#method.to_sql "method laravel::db::Builder::to_sql") returns.

[Transaction](struct.Transaction.md)  
A transaction on one writer connection of a `SQLx` backend, or a savepoint inside one.

[Values](struct.Values.md)  
Column names and the values to write to them, in order. Build them with `values!` or with [`Values::set`](struct.Values.md#method.set "method laravel::db::Values::set").

[Vector](struct.Vector.md)  
An embedding stored in a vector column.

<a id="enums"></a>

## Enums

[AnyConnection](enum.AnyConnection.md)  
A handle to a connection on any enabled backend, chosen at run time from its configuration.

[AnyQuery](enum.AnyQuery.md)  
A raw SQL query on a connection of any enabled backend, from [`db::query!`](macro.query.md "macro laravel::db::query") or [`AnyConnection::query`](enum.AnyConnection.md#method.query "method laravel::db::AnyConnection::query").

[AnyQueryResult](enum.AnyQueryResult.md)  
The result of a write on a connection of any enabled backend: its affected-row count and last inserted ID.

[AnyRow](enum.AnyRow.md)  
A row from a driver-neutral query. Each column decodes when you read it with [`try_get`](enum.AnyRow.md#method.try_get "method laravel::db::AnyRow::try_get").

[AnyTransaction](enum.AnyTransaction.md)  
A transaction, or a savepoint inside one, on a connection of any enabled backend.

[ColumnIndex](enum.ColumnIndex.md)  
A column’s zero-based position or name.

[Direction](enum.Direction.md)  
A sort direction.

[Driver](enum.Driver.md)  
The SQL dialect a connection uses.

[Literal](enum.Literal.md)  
A value to write into SQL as a literal with [`Connection::escape`](struct.Connection.md#method.escape "method laravel::db::Connection::escape").

[Value](enum.Value.md)  
A value to bind to a driver-neutral query, which keeps its SQL type even when it’s NULL.

<a id="traits"></a>

## Traits

[Backend](trait.Backend.md)  
A `SQLx` backend that [`Connection`](struct.Connection.md "struct laravel::db::Connection") supports: `sqlx::Postgres`, `sqlx::MySql`, or `sqlx::Sqlite`, each behind its `database-*` Cargo feature.

[Decode](trait.Decode.md)  
A type that [`AnyRow::try_get`](enum.AnyRow.md#method.try_get "method laravel::db::AnyRow::try_get") can read a column as.

[Embed](trait.Embed.md)  
A struct whose fields are columns of a model’s table, re-exported here beside its derive. A struct whose fields are columns of a model’s table.

[FromRow](trait.FromRow.md)  
A type that a driver-neutral row maps into, for `select_as`, `cursor_as`, and the query builder’s `get`.

[InOrderOfColumn](trait.InOrderOfColumn.md)  
A column that [`Builder::in_order_of`](struct.Builder.md#method.in_order_of "method laravel::db::Builder::in_order_of") orders by, for values of type `V`.

[IntoColumn](trait.IntoColumn.md)  
A type that a query accepts where it takes a column. Strings parse as column names, and expressions pass through unchanged.

[IntoCondition](trait.IntoCondition.md)  
A type that `filter`, `having`, [`any`](fn.any.md "fn laravel::db::any"), and [`all`](fn.all.md "fn laravel::db::all") accept. It may be a condition, a boolean expression, raw SQL, or an `Option` of one of these. A `None` adds no condition, so optional filters need no branching.

[IntoExpr](trait.IntoExpr.md)  
A type that a query accepts where it takes a value. Strings, numbers, and other values become bound parameters. Expressions, raw SQL, conditions, and queries pass through unchanged.

[IntoList](trait.IntoList.md)  
A type that [`Expr::is_in`](struct.Expr.md#method.is_in "method laravel::db::Expr::is_in") accepts as its list, which may be a collection of values or a query.

[IntoRows](trait.IntoRows.md)  
One row or several rows, for [`Builder::insert`](struct.Builder.md#method.insert "method laravel::db::Builder::insert") and [`Builder::upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert").

[IntoSelections](trait.IntoSelections.md)  
A type that a query accepts as a select list. It may be an array or `Vec` of one item type, or a tuple that mixes item types.

[IntoUpdates](trait.IntoUpdates.md)  
The values that [`Builder::upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert") sets on a conflicting row. These are either column names, whose values it copies from the incoming row, or a [`Values`](struct.Values.md "struct laravel::db::Values") map.

[JsonElement](trait.JsonElement.md)  
A type whose `Vec`, slice, or array binds as a JSON array.

[Nullable](trait.Nullable.md)  
A type whose `Option` binds as a typed SQL NULL.

[OrderColumn](trait.OrderColumn.md)  
A column that [`latest`](struct.Builder.md#method.latest "method laravel::db::Builder::latest") and [`oldest`](struct.Builder.md#method.oldest "method laravel::db::Builder::oldest") order by.

<a id="functions"></a>

## Functions

[after_commit](fn.after_commit.md)  
Runs `callback` once the current transaction commits, or right away when no transaction is open.

[all](fn.all.md)  
Return a condition that holds when every one of `conditions` holds. It skips `None` items, and a list with no conditions matches every row.

[any](fn.any.md)  
Return a condition that holds when any of `conditions` holds. It skips `None` items, and a list with no conditions matches no rows.

[begin](fn.begin.md)  
Begin a transaction on the default connection’s writer, which you commit or roll back yourself.

[col](fn.col.md)  
Name a column, such as `col("email")`, `col("users.email")`, or `col("users.*")`, or a path into a JSON column, such as `col("options->theme")` or `col("options->languages[0]")`.

[connection](fn.connection.md)  
Return a handle to the connection registered under `name`, without opening it.

[connection_for](fn.connection_for.md)  
Return a handle to the connection registered under `name` on the `SQLx` backend `DB`, without opening it. See [`default_connection_for`](fn.default_connection_for.md "fn laravel::db::default_connection_for") for an example.

[default_connection](fn.default_connection.md)  
Return a handle to the default connection, without opening it. Inside [`using_connection`](fn.using_connection.md "fn laravel::db::using_connection"), this is the connection that call names.

[default_connection_for](fn.default_connection_for.md)  
Return a handle to the default connection on the `SQLx` backend `DB`, without opening it.

[excluded](fn.excluded.md)  
Read the incoming row’s value of `column` in the updates of an [`upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert").

[exists](fn.exists.md)  
Return a condition that holds when `query` returns at least one row.

[expr](fn.expr.md)  
Turn a value or a subquery into an expression, so that it may be the left side of a comparison.

[is_check_violation](fn.is_check_violation.md)  
Return whether `error` is a `CHECK` constraint violation from the database.

[is_foreign_key_violation](fn.is_foreign_key_violation.md)  
Return whether `error` is a foreign key constraint violation from the database, such as referencing a missing parent row or deleting a row that another table still references.

[is_lost_connection](fn.is_lost_connection.md)  
Return whether `error` means the connection broke, or reached a server that can’t serve it, such as a primary demoted to a read-only replica. Authentication and SQL errors return `false`.

[is_unique_violation](fn.is_unique_violation.md)  
Return whether `error` is a database’s unique constraint violation, such as a duplicate email address.

[listen](fn.listen.md)  
Call `callback` after each successful query on every connection, including the begins, commits, rollbacks, and savepoints of transactions.

[manager](fn.manager.md)  
Return the current application’s [`DatabaseManager`](struct.DatabaseManager.md "struct laravel::db::DatabaseManager").

[random](fn.random.md)  
Return a random number for each row, which sorts the rows in random order when you pass it to `order_by`.

[search](fn.search.md)  
Search `columns` for `terms` with a full-text search, as a condition for `filter`.

[sub](fn.sub.md)  
Use a query as a table named `alias`, which you may pass to [`table`](fn.table.md "fn laravel::db::table") or to a join.

[table](fn.table.md)  
Start a query on a table of the default connection.

[transaction](fn.transaction.md)  
Run `callback` in a transaction on the default connection, returning the callback’s value.

[transaction_with_attempts](fn.transaction_with_attempts.md)  
Run `callback` in a transaction on the default connection, and run it again from the start when the database cancels the transaction for a deadlock or serialization failure.

[union](fn.union.md)  
Combine the rows of `queries` and remove duplicate rows.

[union_all](fn.union_all.md)  
Combine the rows of `queries`, keeping duplicate rows. Otherwise it works as [`union`](fn.union.md "fn laravel::db::union") does.

[using_connection](fn.using_connection.md)  
Run `future` with `name` as its default connection.

[vector](fn.vector.md)  
Turn an embedding into a vector value that you may store in a vector column. Vector values work on PostgreSQL with the pgvector extension and on MariaDB 11.7 or later.

<a id="attributes"></a>

## Attribute Macros

[seeder](attr.seeder.md)  
Mark an async function as a seeder, which fills the database with rows.

<a id="derives"></a>

## Derive Macros

[Embed](derive.Embed.md)  
Derive [`Embed`](trait.Embed.md "trait laravel::db::Embed") for a struct that a model stores in several columns of its table.

[FromRow](derive.FromRow.md)  
Derive [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow") for a struct with named fields, mapping each field from the column with the same name.

[Json](derive.Json.md)  
Derive binding a serializable type as JSON, and decoding it from a JSON column.
