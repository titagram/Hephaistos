> Laravel Rust 0.1.4 · `laravel::db::schema::Schema` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Schema.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#91)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Schema 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#91)

``` rust
pub struct Schema<'a> { /* private fields */ }
```

Creates, changes, and inspects the tables of a connection or a transaction.

Get a `Schema` from `schema()` on a connection or a transaction. Each method consumes the schema, so call `schema()` again for the next change.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#134)

### impl\<'a\> [Schema](struct.Schema.md)\<'a\>

<a id="method.has_table"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#142)

#### `pub fn has_table( self, table: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a table exists. A qualified name such as `"analytics.events"` looks in another PostgreSQL schema, MySQL database, or attached SQLite database.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the query fails.

<a id="method.has_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#179)

#### `pub fn has_column( self, table: impl Into<String>, column: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a table has a column, ignoring case.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the query fails.

<a id="method.has_index"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#198)

#### `pub fn has_index( self, table: impl Into<String>, index: impl IntoIndexName, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a table has an index or a primary key that matches `index`. A name matches while ignoring case, and a list of columns matches an index on exactly those columns, in order.

``` rust
let named = db.schema().has_index("users", "users_email_unique").await?;
let on_columns = db.schema().has_index("users", ["team_id", "created_at"]).await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when the query fails.

<a id="method.has_unique"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#212)

#### `pub fn has_unique( self, table: impl Into<String>, index: impl IntoIndexName, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a table has a unique index or a primary key that matches `index`. A name matches while ignoring case, and a list of columns matches an index on exactly those columns, in order.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the query fails.

<a id="method.has_columns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#237)

#### `pub fn has_columns( self, table: impl Into<String>, columns: impl IntoColumns, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a table has every one of these columns, ignoring case.

``` rust
if !db.schema().has_columns("users", ["first_name", "last_name"]).await? {
    // ...
}
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the query fails.

<a id="method.has_view"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#255)

#### `pub fn has_view( self, view: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<bool, Error>> + Send + 'a>>`

Return whether a view exists, ignoring case. A qualified name such as `"analytics.daily_signups"` looks in another PostgreSQL schema or MySQL database.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the query fails.

<a id="method.views"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#275)

#### `pub fn views( self, ) -> Pin<Box<dyn Future<Output = Result<Vec<View>, Error>> + Send + 'a>>`

Return the views, ordered by schema and name.

On PostgreSQL, these are the views of the schemas on the search path. On MySQL and MariaDB, they are the views of the connection’s database, and on SQLite, the views of the `main` database.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error when the query fails.

<a id="method.foreign_keys"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#300)

#### `pub fn foreign_keys( self, table: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<Vec<ForeignKey>, Error>> + Send + 'a>>`

Return a table’s foreign keys. SQLite doesn’t report their names.

``` rust
use laravel::db::schema::ReferentialAction;

let cascades = db
    .schema()
    .foreign_keys("posts")
    .await?
    .into_iter()
    .any(|key| key.foreign_table == "users" && key.on_delete == ReferentialAction::Cascade);
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error when the query fails. A table that doesn’t exist has no foreign keys.

<a id="method.types"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#367)

#### `pub fn types( self, ) -> Pin<Box<dyn Future<Output = Result<Vec<UserType>, Error>> + Send + 'a>>`

Return the user-defined types of the PostgreSQL schemas on the search path, such as enums and domains. The list leaves out the array type that PostgreSQL creates for each type.

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Returns an error when the query fails. Also returns an error on databases other than PostgreSQL, which have no user-defined types.

<a id="method.tables"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#431)

#### `pub fn tables( self, ) -> Pin<Box<dyn Future<Output = Result<Vec<Table>, Error>> + Send + 'a>>`

Return the tables, ordered by schema and name.

On PostgreSQL, these are the tables of the schemas on the search path. On MySQL and MariaDB, they are the tables of the connection’s database, and on SQLite, the tables of the `main` database.

``` rust
let names: Vec<String> = db
    .schema()
    .tables()
    .await?
    .into_iter()
    .map(|table| table.name)
    .collect();
```

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Returns an error when the query fails.

<a id="method.columns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#482)

#### `pub fn columns( self, table: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<Vec<Column>, Error>> + Send + 'a>>`

Return a table’s columns, in order.

``` rust
for column in db.schema().columns("users").await? {
    let null = if column.nullable { "null" } else { "not null" };

    println!("{} {} {null}", column.name, column.type_name);
}
```

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Returns an error when the query fails. A table that doesn’t exist has no columns.

<a id="method.indexes"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#538)

#### `pub fn indexes( self, table: impl Into<String>, ) -> Pin<Box<dyn Future<Output = Result<Vec<Index>, Error>> + Send + 'a>>`

Return a table’s indexes and primary key, ordered by name.

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Returns an error when the query fails. A table that doesn’t exist has no indexes.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#104)

### impl\<'a\> [Schema](struct.Schema.md)\<'a\>

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#137)

#### `pub fn create( self, table: impl Into<String>, define: impl FnOnce(&mut Blueprint), ) -> Change<'a>`

Create a table with the columns, indexes, and constraints that `define` adds to its blueprint.

A qualified name such as `"analytics.events"` creates the table in another PostgreSQL schema, or in another MySQL or MariaDB database.

``` rust
use laravel::db::col;

tx.schema().create("posts", |table| {
    table.id();
    table.foreign_id("user_id").constrained().cascade_on_delete();
    table.string("title");
    table.string("status").default("draft");
    table.integer("votes").default(0);
    table.timestamps();

    table.check("posts_votes_check", col("votes").ge(0));
}).await?;
```

<a id="method.alter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#171)

#### `pub fn alter( self, table: impl Into<String>, define: impl FnOnce(&mut Blueprint), ) -> Change<'a>`

Change a table by adding, changing, renaming, or dropping its columns, indexes, and constraints.

SQLite can’t change columns, primary keys, foreign keys, or checks in place, and can’t add a column that needs a computed value. For those changes, `alter` rebuilds the table on SQLite, keeping its rows and indexes.

A rebuild runs in one transaction. An `autoincrement` key keeps counting where it left off, and views that select from the table keep working. Foreign key checks are off during the rebuild, so rows in other tables that reference the table aren’t deleted. Before the transaction commits, SQLite checks every reference, and a change that breaks one rolls back.

SQLite can’t turn foreign key checks off inside a transaction that you opened yourself. In such a transaction, rebuilding a table that other rows reference fails with an error that names the referencing table.

``` rust
tx.schema().alter("users", |table| {
    table.string("nickname").nullable().after("name");
    table.string("name").length(100).change();
    table.rename_column("bio", "about");
    table.drop_column("legacy_flags");
}).await?;
```

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#179)

#### `pub fn drop(self, table: impl Into<String>) -> Change<'a>`

Drop a table. Awaiting the change fails if the table doesn’t exist.

<a id="method.drop_if_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#188)

#### `pub fn drop_if_exists(self, table: impl Into<String>) -> Change<'a>`

Drop a table if it exists.

<a id="method.rename"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#199)

#### `pub fn rename( self, from: impl Into<String>, to: impl Into<String>, ) -> Change<'a>`

Rename a table. The table’s indexes and foreign keys keep their names. On PostgreSQL, the primary key is renamed after the new table name, so [`Blueprint::drop_primary`](struct.Blueprint.md#method.drop_primary "method laravel::db::schema::Blueprint::drop_primary") still finds it.

<a id="method.without_foreign_key_constraints"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#242)

#### `pub async fn without_foreign_key_constraints<T>( self, callback: impl AsyncFnOnce(&mut AnyTransaction<'_>) -> Result<T, Error>, ) -> Result<T, Error>`

Run `callback` in a transaction with foreign key checks off, so that you may truncate or seed tables in any order.

Queries on this connection inside the callback join the transaction. The checks turn back on when the transaction ends, even when the callback fails. SQLite also checks every reference before the transaction commits, so the callback must not leave any reference broken.

PostgreSQL can’t turn foreign key checks off. Instead, it defers the checks of foreign keys created as `deferrable` until the commit. On PostgreSQL, `truncate` also removes the rows that reference a truncated table.

If a transaction is already open on the connection, such as a seeder’s, the callback runs in a savepoint and the checks stay off until the savepoint ends. Then the checks turn back on, and PostgreSQL checks the deferred references.

``` rust
use laravel::db;

db.schema()
    .without_foreign_key_constraints(async |_| {
        db::table("users").truncate().await?;
        db::table("posts").truncate().await
    })
    .await?;
```

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Returns the callback’s error. Also fails when the transaction can’t begin, when a reference fails the check, or when the transaction can’t commit.

A transaction’s schema can’t change the checks, so calling this method on one fails. Call it on the connection’s schema instead.

<a id="method.ensure_vector_extension"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#289)

#### `pub fn ensure_vector_extension(self) -> Change<'a>`

On PostgreSQL, create the pgvector extension if it doesn’t exist, so that tables may have [`vector`](struct.Blueprint.md#method.vector "method laravel::db::schema::Blueprint::vector") columns. On other databases, awaiting the change fails.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#95)

### `impl Debug for Schema<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#96)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
