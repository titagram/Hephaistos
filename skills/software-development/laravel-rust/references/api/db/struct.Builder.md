> Laravel Rust 0.1.4 · `laravel::db::Builder` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Builder.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#160)

[laravel](../index.md)::[db](index.md)

# Struct Builder 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#160)

``` rust
pub struct Builder<M = ()> { /* private fields */ }
```

A query you build clause by clause and run with a method such as [`get`](#method.get "method laravel::db::Builder::get"), [`first`](#method.first "method laravel::db::Builder::first"), or [`update`](#method.update "method laravel::db::Builder::update").

Each clause method takes the query by value and returns the changed query. The methods that run a query borrow it, so you may count a query’s rows and then fetch them with the same query. A query owns its values, which makes it `Send` and `'static`. You may store a query, return it from a function, or clone it to build several different queries from it. The future that runs a query doesn’t borrow the query.

`M` is the model a query returns, such as `User` for `User::query()`. A query from [`db::table`](fn.table.md "fn laravel::db::table") has no model, so each method that runs it maps the rows into the type that method names.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Builder"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#123)

### `impl Builder`

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#145)

#### `pub fn get<T>(&self) -> impl Future<Output = Result<Vec<T>, Error>> + use<T>`

where T: [FromRow](trait.FromRow.md),

Run the query and map every row with [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow").

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow)]
struct User {
    id: i64,
    name: String,
}

let users: Vec<User> = db::table("users").filter(col("active").eq(true)).get().await?;
let names: Vec<String> = db::table("users").select(["name"]).get().await?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#156)

#### `pub fn first<T>( &self, ) -> impl Future<Output = Result<Option<T>, Error>> + use<T>`

where T: [FromRow](trait.FromRow.md),

Run the query and return the first row, or `None` when no row matches.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#176)

#### `pub fn find<T>( &self, id: impl IntoExpr, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return the row whose `id` column equals `id`, or `None` when no row has that `id`.

``` rust
let user: Option<User> = db::table("users").find(42).await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.sole"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#191)

#### `pub fn sole<T>(&self) -> impl Future<Output = Result<T, Error>> + use<T>`

where T: [FromRow](trait.FromRow.md),

Run the query and return the only matching row.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails with [`RecordNotFound`](struct.RecordNotFound.md "struct laravel::db::RecordNotFound") when no row matches, which responds with a 404, and with [`MultipleRecordsFound`](struct.MultipleRecordsFound.md "struct laravel::db::MultipleRecordsFound") when several rows match, which responds with a 500. To tell them apart, check `error.is::<db::RecordNotFound>()`. Also fails when the query’s connection can’t be resolved, when the query fails, or when the row doesn’t map into `T`.

<a id="method.value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#225)

#### `pub fn value<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return one column of the first row, or `None` when no row matches or the value is NULL.

If the query’s select already returns `column`, such as under an alias, the query keeps its select. Otherwise it selects only `column`.

``` rust
use laravel::db::{self, col};

let email: Option<String> = db::table("users")
    .filter(col("name").eq("Taylor"))
    .value("email")
    .await?;
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.pluck"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#256)

#### `pub fn pluck<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Vec<T>, Error>> + Send>>`

where T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return one column of every row. Use `Option<T>` when the column can be NULL.

If the query’s select already returns `column`, such as under an alias, the query keeps its select. Otherwise it selects only `column`.

``` rust
use laravel::db::{self, col};

let titles: Vec<String> = db::table("posts")
    .filter(col("featured").eq(true))
    .pluck("title")
    .await?;

let headlines: Vec<String> = db::table("posts")
    .select([db::raw!("upper(title)").alias("headline")])
    .pluck("headline")
    .await?;
```

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="impl-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#300)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#343)

#### `pub fn exists(&self) -> impl Future<Output = Result<bool, Error>> + use<M>`

Return whether any row matches the query.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#360)

#### `pub fn count(&self) -> impl Future<Output = Result<u64, Error>> + use<M>`

Return the number of matching rows. When the query has `distinct`, grouping, `having`, a limit, or an offset, `count` counts the rows that the query returns.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#371)

#### `pub fn min<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the smallest value of a column, or `None` when no row matches.

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#381)

#### `pub fn max<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the largest value of a column, or `None` when no row matches.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#406)

#### `pub fn sum<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the sum of a column, or `None` when no row matches.

A sum of integers decodes into `i64` or [`Decimal`](../numeric/struct.Decimal.md "struct laravel::numeric::Decimal") on every driver, even though PostgreSQL and MySQL compute it as a decimal.

``` rust
use laravel::db::{self, col};
use laravel::numeric::Decimal;

let revenue: Option<Decimal> = db::table("orders")
    .filter(col("status").eq("paid"))
    .sum("total")
    .await?;
```

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#421)

#### `pub fn avg( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<f64>, Error>> + Send>>`

Return the average of a column as a float, or `None` when no row matches.

``` rust
let rating: Option<f64> = laravel::db::table("reviews").avg("stars").await?;
```

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="impl-Builder-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#445)

### `impl Builder`

Methods that map rows into a type the caller names.

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#466)

#### `pub fn cursor<T>(&self) -> Pin<Box<dyn Stream<Item = Result<T, Error>> + Send>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream the rows of one query, mapping each row into `T`, without loading every row into memory.

``` rust
use laravel::db;
use laravel::stream::TryStreamExt;

let mut emails = db::table("users").select(["email"]).cursor::<String>();

while let Some(email) = emails.try_next().await? {
    println!("{email}");
}
```

<a id="errors-12"></a>

##### [§](#errors-12)Errors

The stream yields an error when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.chunk"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#493)

#### `pub fn chunk<T>( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<T>, Error>> + Send>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream pages of `size` rows, fetching each page with a limit and an offset.

The query needs an `order_by` so that pages don’t overlap. The stream fetches each page only when you poll it for that page, so your loop body runs between the queries. If the loop body changes which rows the query matches, use [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id") instead.

``` rust
use laravel::db;
use laravel::stream::TryStreamExt;

let mut total = 0;
let mut pages = db::table("users").select(["email"]).order_by("id").chunk::<String>(100);
while let Some(emails) = pages.try_next().await? {
    total += emails.len();
}
```

<a id="errors-13"></a>

##### [§](#errors-13)Errors

When the query has no `order_by` or `size` is 0, the stream’s first item is an error and no query runs. The stream ends after the first error from a query or from mapping a row.

<a id="method.chunk_by_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#567)

#### `pub fn chunk_by_id<T>( &self, size: u64, key: impl Into<Order>, ) -> Pin<Box<dyn Stream<Item = Result<Vec<T>, Error>> + Send>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream pages of `size` rows ordered by an integer key column. Each page starts after the last key of the previous page, so the pages stay correct when the loop body updates or deletes rows.

Pass the column name for ascending keys, or `col("id").desc()` for descending keys. The selected columns must include the key column, and `chunk_by_id` replaces the query’s ordering.

``` rust
use laravel::db::{self, col, values};
use laravel::stream::TryStreamExt;

#[derive(db::FromRow)]
struct User {
    id: i64,
}

let mut pages = db::table("users")
    .filter(col("active").eq(false))
    .chunk_by_id::<User>(100, "id");

while let Some(users) = pages.try_next().await? {
    let ids: Vec<i64> = users.iter().map(|user| user.id).collect();

    db::table("users")
        .filter(col("id").is_in(&ids))
        .update(values! { archived: true })
        .await?;
}
```

<a id="errors-14"></a>

##### [§](#errors-14)Errors

When `size` is 0 or the key isn’t a column name, the stream’s first item is an error and no query runs. The stream ends after the first error from a query, from decoding a key, or from mapping a row.

<a id="method.lazy_by_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#659)

#### `pub fn lazy_by_id<T>( &self, size: u64, key: impl Into<Order>, ) -> Pin<Box<dyn Stream<Item = Result<T, Error>> + Send>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream rows one at a time, fetching them in pages of `size` as [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id") does.

The key follows the same rules. Pass a column name for ascending keys, or `col("id").desc()` for descending keys.

``` rust
use laravel::db::{self, col};
use laravel::stream::TryStreamExt;

#[derive(db::FromRow)]
struct User {
    id: i64,
    email: String,
}

let mut newest_first = db::table("users").lazy_by_id::<User>(500, col("id").desc());
while let Some(user) = newest_first.try_next().await? {
    println!("{}", user.email);
}
```

<a id="errors-15"></a>

##### [§](#errors-15)Errors

The stream yields the same errors as [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="impl-Builder-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#677)

### `impl Builder`

Methods that write plain rows, which only `db::table` queries have. A model writes rows with its own typed functions, such as `Post::insert` and `Post::upsert`.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#695)

#### `pub fn insert<R>( &self, rows: R, ) -> impl Future<Output = Result<u64, Error>> + use<R>`

where R: [IntoRows](trait.IntoRows.md),

Insert one row, or several rows from an array or a `Vec`, and return the number of rows inserted. Inserting no rows runs no query.

``` rust
use laravel::db::{self, values};

db::table("users").insert([
    values! { name: "Taylor", votes: 0 },
    values! { name: "Abigail", votes: 3 },
]).await?;
```

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Fails when the rows have different columns or when the query fails.

<a id="method.insert_or_ignore"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#705)

#### `pub fn insert_or_ignore<R>( &self, rows: R, ) -> impl Future<Output = Result<u64, Error>> + use<R>`

where R: [IntoRows](trait.IntoRows.md),

Insert rows, skipping rows that would violate a unique index, and return the number of rows inserted.

<a id="errors-17"></a>

##### [§](#errors-17)Errors

Fails when the rows have different columns or when the query fails.

<a id="method.upsert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#741)

#### `pub fn upsert<R, K, U>( &self, rows: R, unique_by: K, updates: U, ) -> impl Future<Output = Result<u64, Error>> + use<R, K, U>`

where R: [IntoRows](trait.IntoRows.md), K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoColumn](trait.IntoColumn.md), U: [IntoUpdates](trait.IntoUpdates.md),

Insert rows, and update the existing rows that conflict with them on the `unique_by` columns instead.

`updates` is either a list of the columns to copy from the incoming row, or a [`Values`](struct.Values.md "struct laravel::db::Values") map that may use [`excluded`](fn.excluded.md "fn laravel::db::excluded") to read the incoming value. `upsert` returns the driver’s count of affected rows, and MySQL counts each updated row twice.

``` rust
use laravel::db::{self, values};

db::table("flights")
    .upsert(
        [
            values! { departure: "Oakland", destination: "San Diego", price: 99 },
            values! { departure: "Chicago", destination: "New York", price: 150 },
        ],
        ["departure", "destination"],
        ["price"],
    )
    .await?;
```

MySQL updates the rows that conflict on any unique index, whatever `unique_by` names, and needs version 8.0.19 or later. PostgreSQL and SQLite need a unique index on exactly the `unique_by` columns.

<a id="errors-18"></a>

##### [§](#errors-18)Errors

Fails when `unique_by` or `updates` is empty, when the rows have different columns, or when the query fails.

<a id="method.insert_using"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#808)

#### `pub fn insert_using<K, N>( &self, columns: K, query: Builder<N>, ) -> impl Future<Output = Result<u64, Error>> + use<K, N>`

where K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoColumn](trait.IntoColumn.md),

Insert the rows that `query` returns, and return the number of rows inserted.

`columns` names the columns to fill, in the order that `query` selects them. If `columns` is empty, the selected values fill the table’s columns in order. `query` runs on this query’s connection.

``` rust
use laravel::db::{self, col};

let inactive = db::table("users")
    .select(["id", "email"])
    .filter(col("active").eq(false));

let archived = db::table("archived_users")
    .insert_using(["user_id", "email"], inactive)
    .await?;
```

<a id="errors-19"></a>

##### [§](#errors-19)Errors

Fails when a column isn’t a plain column name or when the query fails.

<a id="method.insert_get_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#843)

#### `pub fn insert_get_id( &self, row: Values, column: &str, ) -> impl Future<Output = Result<i64, Error>> + use<>`

Insert one row and return the value of its integer key column, `column`.

On PostgreSQL and SQLite, the insert reads the key with `returning`. On MySQL and MariaDB, it reads the row’s auto-increment value.

``` rust
use laravel::db::{self, values};

let id = db::table("users")
    .insert_get_id(values! { name: "Taylor", email: "taylor@example.com" }, "id")
    .await?;
```

<a id="errors-20"></a>

##### [§](#errors-20)Errors

Fails when the insert returns no key or when the query fails.

<a id="method.update_or_insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#879)

#### `pub fn update_or_insert( &self, attributes: Values, values: Values, ) -> impl Future<Output = Result<(), Error>> + use<>`

Update the rows that match `attributes` with `values`. If no row matches, insert `attributes` and `values` together as a new row.

`update_or_insert` checks for a match and then writes in a separate query, so two concurrent callers may both insert a row. Use [`Self::upsert`](#method.upsert "method laravel::db::Builder::upsert") for an atomic write.

``` rust
use laravel::db::{self, values};

db::table("users")
    .update_or_insert(values! { email: "taylor@example.com" }, values! { name: "Taylor" })
    .await?;
```

<a id="errors-21"></a>

##### [§](#errors-21)Errors

Fails in the same cases as [`Self::update`](#method.update "method laravel::db::Builder::update") and [`Self::insert`](#method.insert "method laravel::db::Builder::insert").

<a id="impl-Builder%3CM%3E-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#915)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

<a id="method.truncate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#981)

#### `pub fn truncate(&self) -> impl Future<Output = Result<(), Error>> + use<M>`

Delete every row of the table and reset its auto-increment counter. On PostgreSQL, `truncate` also truncates the tables whose foreign keys reference this table. On SQLite, `truncate` deletes the rows and resets the counter in a transaction or savepoint.

<a id="errors-22"></a>

##### [§](#errors-22)Errors

Fails when the query’s source isn’t a table or when the query fails. On SQLite, also fails when the transaction cannot start or a transaction guard rejects it.

<a id="method.to_sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1057)

#### `pub fn to_sql(&self) -> Result<Sql, Error>`

Return the SQL and bindings that this query runs as a select on its connection, for debugging and tests.

``` rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::db::{DatabaseManager, Value, col};

let connection = DatabaseManager::new(&Database::default(), "/tmp")
    .connect(ConnectionConfig::new("sqlite::memory:"))?;

let sql = connection.table("users").filter(col("votes").gt(100)).to_sql()?;

assert_eq!(sql.text(), "select * from `users` where `votes` > ?");

let votes: Value = 100.into();
assert_eq!(sql.bindings(), [votes]);
```

<a id="errors-23"></a>

##### [§](#errors-23)Errors

Fails when the query’s connection can’t be resolved or when the query can’t compile.

<a id="method.into_query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1069)

#### `pub fn into_query(self) -> AnyQuery<'static>`

Return the compiled select as a raw query, for reading [`AnyRow`](enum.AnyRow.md "enum laravel::db::AnyRow")s or setting [`AnyQuery`](enum.AnyQuery.md "enum laravel::db::AnyQuery") options.

If the connection can’t be resolved or the query can’t compile, the returned query fails with that error when it runs.

<a id="impl-Builder-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1342)

### `impl Builder`

Methods that write columns named by strings. A model query takes typed columns instead, through its own `update`, `increment`, and `decrement`, and takes string-keyed values through `update_values`.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1363)

#### `pub fn update( &self, values: Values, ) -> impl Future<Output = Result<u64, Error>> + use<>`

Update the matching rows and return how many rows changed.

Each value is an expression, so `col("votes") + 1` increments the column. A JSON path key, such as `"options->theme"`, sets one key of a JSON column.

``` rust
use laravel::db::{self, col, values};

db::table("users")
    .filter(col("id").eq(1))
    .update(values! { votes: col("votes") + 1, "options->theme": "dark" })
    .await?;
```

<a id="errors-24"></a>

##### [§](#errors-24)Errors

Fails when `values` is empty, when the query has joins, a `having`, a union, an ordering, a limit, or an offset, or when the query fails.

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1372)

#### `pub fn increment<A>( &self, column: &str, amount: A, ) -> impl Future<Output = Result<u64, Error>> + use<A>`

where A: [IntoExpr](trait.IntoExpr.md),

Add `amount` to a column of the matching rows, and return how many rows changed.

<a id="errors-25"></a>

##### [§](#errors-25)Errors

Fails in the same cases as [`Self::update`](#method.update "method laravel::db::Builder::update").

<a id="method.decrement"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1381)

#### `pub fn decrement<A>( &self, column: &str, amount: A, ) -> impl Future<Output = Result<u64, Error>> + use<A>`

where A: [IntoExpr](trait.IntoExpr.md),

Subtract `amount` from a column of the matching rows, and return how many rows changed.

<a id="errors-26"></a>

##### [§](#errors-26)Errors

Fails in the same cases as [`Self::update`](#method.update "method laravel::db::Builder::update").

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1391)

#### `pub fn delete(&self) -> impl Future<Output = Result<u64, Error>> + use<>`

Delete the matching rows and return how many rows were deleted.

<a id="errors-27"></a>

##### [§](#errors-27)Errors

Fails when the query has joins, a `having`, a union, an ordering, a limit, or an offset, or when the query fails.

<a id="impl-Builder-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#306)

### `impl Builder`

Methods of queries that map rows themselves, rather than into a model.

<a id="method.select"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#314)

#### `pub fn select(self, columns: impl IntoSelections) -> Builder`

Replace the selected columns.

A string names a column and may give it an alias, as in `["id", "users.name as author"]`. To mix column names and expressions, pass a tuple, such as `("user_id", col("votes").sum().alias("total"))`.

A model query has no `select`, because a model needs every column.

<a id="method.add_select"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#329)

#### `pub fn add_select(self, columns: impl IntoSelections) -> Builder`

Add columns to the selection.

When the query selects no columns yet, an added subquery keeps every column of the table, so `add_select([posts.alias("posts_count")])` reads each row along with its post count. Added columns and expressions replace the `*` instead.

A model query has no `add_select`, because a model reads only its own columns. A model’s relation fields hold the values that `with_count`, `with_sum`, and the other `with_*` aggregate methods compute. To read other values, map the rows into a [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow") type instead.

<a id="impl-Builder%3CM%3E-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#345)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

<a id="method.alias"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#430)

#### `pub fn alias(self, alias: impl Into<String>) -> Selection`

Select this query’s single value under a name, as a column of an outer query.

``` rust
use laravel::db::{self, col};

let posts = db::table("posts")
    .select([col("*").count()])
    .filter(col("posts.user_id").eq(col("users.id")));

let users = db::table("users").select(("name", posts.alias("posts_count")));
```

<a id="method.asc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#435)

#### `pub fn asc(self) -> Order`

Order an outer query by this query’s single value, smallest first.

<a id="method.desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#450)

#### `pub fn desc(self) -> Order`

Order an outer query by this query’s single value, largest first.

``` rust
use laravel::db::{self, col};

let last_login = db::table("logins")
    .select([col("created_at").max()])
    .filter(col("logins.user_id").eq(col("users.id")));

let users = db::table("users").order_by(last_login.desc());
```

<a id="method.distinct"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#455)

#### `pub fn distinct(self) -> Builder<M>`

Return only distinct rows.

<a id="method.join"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#471)

#### `pub fn join( self, source: impl Into<Source>, on: impl Into<Condition>, ) -> Builder<M>`

Add an `inner join` on `source`, which keeps only the rows that match `on`.

`on` may be any condition. It may compare two columns, compare a column with a value, or group several conditions.

``` rust
use laravel::db::{self, col};

let query = db::table("users")
    .join("contacts as c", col("c.user_id").eq(col("users.id")) & col("c.kind").eq("primary"));
```

<a id="method.left_join"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#477)

#### `pub fn left_join( self, source: impl Into<Source>, on: impl Into<Condition>, ) -> Builder<M>`

Add a `left join` on `source`, which keeps every row of the query and fills the joined columns with NULL where no row matches `on`.

<a id="method.right_join"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#483)

#### `pub fn right_join( self, source: impl Into<Source>, on: impl Into<Condition>, ) -> Builder<M>`

Add a `right join` on `source`, which keeps every row of `source` and fills the query’s columns with NULL where no row matches `on`.

<a id="method.cross_join"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#489)

#### `pub fn cross_join(self, source: impl Into<Source>) -> Builder<M>`

Add a `cross join` on `source`, which pairs every row of the query with every row of `source`.

<a id="method.filter"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#511)

#### `pub fn filter(self, condition: impl IntoCondition) -> Builder<M>`

Keep the rows that meet `condition`.

Each call adds its condition with `and`. An `|` inside one call’s condition never regroups the conditions of other calls. Passing `None` adds no condition.

``` rust
use laravel::db::{self, col};

let role: Option<&str> = Some("admin");
let query = db::table("users")
    .filter(col("status").eq("featured") | col("votes").ge(50))
    .filter(role.map(|role| col("role").eq(role)));
```

<a id="method.group_by"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#517)

#### `pub fn group_by( self, columns: impl IntoIterator, ) -> Builder<M>`

where \<impl [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html) as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoColumn](trait.IntoColumn.md),

Group the rows by columns or expressions.

<a id="method.having"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#525)

#### `pub fn having(self, condition: impl IntoCondition) -> Builder<M>`

Keep the groups that meet `condition`, such as `col("*").count().gt(10)`.

<a id="method.order_by"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#532)

#### `pub fn order_by(self, order: impl Into<Order>) -> Builder<M>`

Order the rows by a column name in ascending order, or by an expression with a direction, such as `col("created_at").desc()`. Each call adds to the existing ordering.

<a id="method.latest"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#551)

#### `pub fn latest(self, column: impl OrderColumn<M>) -> Builder<M>`

Order the rows by `column`, newest first.

On a [`db::table`](fn.table.md "fn laravel::db::table") query, `column` is a column name or an expression, such as `col(..)` or `db::raw!(..)`. On a model query, it is a column of the model or of a join row, such as `Post::created_at`, as [`OrderColumn`](trait.OrderColumn.md "trait laravel::db::OrderColumn") describes. Each call adds to the existing ordering, as [`order_by`](#method.order_by "method laravel::db::Builder::order_by") does.

``` rust
use laravel::db;

let logins = db::table("logins").latest("created_at").limit(10);
let posts = Post::query().latest(Post::created_at);
```

<a id="method.oldest"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#557)

#### `pub fn oldest(self, column: impl OrderColumn<M>) -> Builder<M>`

Order the rows by `column`, oldest first. `column` takes the same forms as it does for [`latest`](#method.latest "method laravel::db::Builder::latest").

<a id="method.in_order_of"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#573)

#### `pub fn in_order_of<V>( self, column: impl InOrderOfColumn<V>, values: impl IntoIterator<Item = V>, ) -> Builder<M>`

where V: [IntoExpr](trait.IntoExpr.md),

Order the rows by the position of their `column` value in `values`. Rows whose value isn’t in the list come last.

The values bind as parameters. A model column accepts only values of its own type, as [`InOrderOfColumn`](trait.InOrderOfColumn.md "trait laravel::db::InOrderOfColumn") describes. A `None` value matches NULL, and an empty list adds no ordering. `cursor_paginate` and union queries can’t order by the list.

``` rust
use laravel::db;

let orders = db::table("orders").in_order_of("status", ["shipped", "delivered", "cancelled"]);
```

<a id="method.unordered"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#594)

#### `pub fn unordered(self) -> Builder<M>`

Remove every ordering, so that later `order_by` calls start a new ordering.

``` rust
use laravel::db::{self, col};

let newest = db::table("posts").order_by(col("created_at").desc());
let by_title = newest.clone().unordered().order_by("title");
```

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#600)

#### `pub const fn limit(self, limit: u64) -> Builder<M>`

Return at most `limit` rows.

<a id="method.offset"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#606)

#### `pub const fn offset(self, offset: u64) -> Builder<M>`

Skip the first `offset` rows.

<a id="method.for_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#613)

#### `pub const fn for_page(self, page: u64, per_page: u64) -> Builder<M>`

Return page `page`, with `per_page` rows on each page. Pages start at 1, and page 0 returns the same rows as page 1.

<a id="method.lock_for_update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#620)

#### `pub const fn lock_for_update(self) -> Builder<M>`

Lock the selected rows for update until the transaction ends. A locking query reads from the write connection. SQLite has no row locks, so the query leaves the clause out there.

<a id="method.shared_lock"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#626)

#### `pub const fn shared_lock(self) -> Builder<M>`

Lock the selected rows against writes by other transactions until the transaction ends. A locking query reads from the write connection. On SQLite, the query leaves the clause out.

<a id="method.skip_locked"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#645)

#### `pub const fn skip_locked(self) -> Builder<M>`

Leave out the rows that another transaction has locked instead of waiting for them, so that several workers can each claim different rows.

`skip_locked` changes the query’s existing lock. If the query has no lock, it locks the rows for update. It needs MySQL 8.0 or later, or MariaDB 10.6 or later.

``` rust
use laravel::db::{self, col};

let next_job = db::table("jobs")
    .filter(col("reserved_at").is_null())
    .order_by("id")
    .limit(1)
    .skip_locked();
```

<a id="method.no_wait"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#655)

#### `pub const fn no_wait(self) -> Builder<M>`

Fail at once when another transaction has locked a selected row, instead of waiting for the lock.

`no_wait` changes the query’s existing lock. If the query has no lock, it locks the rows for update. It needs MySQL 8.0 or later, or MariaDB 10.3 or later.

<a id="method.similar_to"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#686)

#### `pub fn similar_to( self, column: impl IntoColumn, embedding: &[f32], min_similarity: f64, ) -> Builder<M>`

Keep the rows whose vector `column` has a cosine similarity of at least `min_similarity` to `embedding`, and order them from most to least similar.

The similarity is 1 minus the [cosine distance](struct.Expr.md#method.cosine_distance "method laravel::db::Expr::cosine_distance"), so a similarity of 1 means the vectors point in the same direction. The query runs on PostgreSQL with the pgvector extension and on MariaDB 11.7 or later. `embedding` must have as many dimensions as the column. If it doesn’t, PostgreSQL fails the query and MariaDB returns no rows.

``` rust
use laravel::db;

let embedding: Vec<f32> = vec![0.12, -0.53, 0.88];
let documents = db::table("documents").similar_to("embedding", &embedding, 0.4).limit(10);
```

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#703)

#### `pub fn scope(self, clauses: impl FnOnce(Builder<M>) -> Builder<M>) -> Builder<M>`

Apply `clauses` to this query, such as a reusable scope function.

``` rust
use laravel::db::{self, Builder, col};

fn popular(query: Builder) -> Builder {
    query.filter(col("votes").ge(100)).order_by(col("votes").desc())
}

let posts = db::table("posts").scope(popular).limit(10);
```

<a id="method.when"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#717)

#### `pub fn when( self, condition: bool, clauses: impl FnOnce(Builder<M>) -> Builder<M>, ) -> Builder<M>`

Apply `clauses` when `condition` holds.

``` rust
use laravel::db::{self, col};

let newest_first = true;
let query = db::table("posts").when(newest_first, |query| {
    query.order_by(col("created_at").desc())
});
```

<a id="method.when_some"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#729)

#### `pub fn when_some<V>( self, value: Option<V>, clauses: impl FnOnce(Builder<M>, V) -> Builder<M>, ) -> Builder<M>`

Apply `clauses` when `value` is `Some`, passing them the value inside it.

``` rust
use laravel::db::{self, col};

let per_page: Option<u64> = Some(25);
let query = db::table("posts").when_some(per_page, |query, per_page| query.limit(per_page));
```

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#744)

#### `pub fn connection(self, name: impl Into<String>) -> Builder<M>`

Run the query on the connection named `name`. The query resolves the connection when it runs, and fails then if the application defines no connection with that name.

``` rust
use laravel::db::{self, col};

let signups = db::table("events").connection("reporting").filter(col("kind").eq("signup"));
```

<a id="method.use_write_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#751)

#### `pub const fn use_write_connection(self) -> Builder<M>`

Read from the write connection, for reads that must see writes made earlier in the same request.

<a id="impl-Builder%3CM%3E-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#774)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

where M: [Model](../model/trait.Model.md),

Methods that create through a model query, such as the query of a relation.

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#797)

#### `pub fn create(&self) -> <M as Model>::Create`

Starts a create of a row, like the model’s `create`.

When the query is a relation’s query, such as `post.comments()`, the create also sets the foreign key. The foreign key replaces any value that the create sets for the same column.

``` rust
let comment = post
    .comments()
    .create()
    .body("Great post!")
    .user_id(user.id)
    .await?;

assert_eq!(comment.post_id, post.id);
```

<a id="method.create_many"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#807)

#### `pub fn create_many<V>( &self, creates: impl IntoIterator<Item = V>, ) -> CreateMany<M>`

where V: [IntoCreate](../model/trait.IntoCreate.md)\<M\>,

Creates a row from each of `creates` in one transaction, like [`Self::create`](#method.create "method laravel::db::Builder::create").

<a id="errors-28"></a>

##### [§](#errors-28)Errors

Returns the same errors as a single create. An error rolls back every row.

<a id="impl-Builder%3CM%3E-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#173)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

where M: [Model](../model/trait.Model.md),

Methods that run the query and read its rows into the query’s model.

<a id="method.get-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#189)

#### `pub fn get(&self) -> impl Future<Output = Result<Vec<M>, Error>> + Send + use<M>`

Runs the query and returns every matching model.

``` rust
let users: Vec<User> = User::query().filter(User::votes.gt(100)).get().await?;
```

<a id="errors-29"></a>

##### [§](#errors-29)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#223)

#### `pub fn paginate(&self, per_page: u64) -> Paginate<Paginator<M>>`

Counts the matching models, then fetches the requested page of `per_page` models with the query’s relations loaded.

The page number comes from the current request’s `page` query parameter. A `per_page` of 0 counts as 1. When the page is past the last match, the method only runs the count.

``` rust
let posts = Post::query().order_by(Post::id.desc()).paginate(15).await?;
```

<a id="errors-30"></a>

##### [§](#errors-30)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.simple_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#239)

#### `pub fn simple_paginate(&self, per_page: u64) -> Paginate<SimplePaginator<M>>`

Fetches the requested page of `per_page` models with the query’s relations loaded, without counting every matching model.

The method fetches one more model than the page holds, to learn whether another page follows.

<a id="errors-31"></a>

##### [§](#errors-31)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.cursor_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#280)

#### `pub fn cursor_paginate(&self, per_page: u64) -> Paginate<CursorPaginator<M>>`

Fetches the page of `per_page` models that follows the current request’s `cursor` query parameter, with the query’s relations loaded.

A page’s cursor holds the values of the ordered columns for the page’s last model, so the next page starts after that model. A query without `order_by` orders by the model’s key. [`Builder::cursor_paginate`](#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") describes the cursor in more detail.

``` rust
let posts = Post::query()
    .order_by(Post::created_at.desc())
    .order_by(Post::id.desc())
    .cursor_paginate(15)
    .await?;
```

<a id="errors-32"></a>

##### [§](#errors-32)Errors

Returns an error before running any query in these cases:

- The query has a `union`.
- The query orders by a column of an `Option` type.
- The query orders by an expression that isn’t a column or a select alias.
- The query orders by two columns that a row holds under one name, such as `posts.id` and `users.id`.

After the query runs, it returns an error when a row lacks an ordered column or holds NULL in one. For example, a row lacks a joined table’s column when the query doesn’t select it. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#312)

#### `pub fn first( &self, ) -> impl Future<Output = Result<Option<M>, Error>> + Send + use<M>`

Returns the first matching model, or `None` when no row matches.

<a id="errors-33"></a>

##### [§](#errors-33)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#341)

#### `pub fn first_or_fail( &self, ) -> impl Future<Output = Result<M, Error>> + Send + use<M>`

Returns the first matching model, or an error when no row matches.

``` rust
let flight = Flight::query().filter(Flight::legs.gt(3)).first_or_fail().await?;
```

<a id="errors-34"></a>

##### [§](#errors-34)Errors

Returns [`ModelNotFound`](../model/struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when no row matches. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#369)

#### `pub fn find<K>( &self, key: K, ) -> impl Future<Output = Result<Option<M>, Error>> + Send + use<M, K>`

where K: [ComparableTo](../model/trait.ComparableTo.md)\<\<M as [Model](../model/trait.Model.md)\>::[Key](../model/trait.Model.md#associatedtype.Key)\>,

Returns the model whose key is `key`, or `None` when no row has the key.

The key may be any value that the key column’s [`eq`](../model/struct.Column.md#method.eq "method laravel::model::Column::eq") accepts, such as a `&str` for a `String` key.

``` rust
let user: Option<User> = User::query().find(42).await?;
```

<a id="errors-35"></a>

##### [§](#errors-35)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#381)

#### `pub fn find_or_fail<K>( &self, key: K, ) -> impl Future<Output = Result<M, Error>> + Send + use<M, K>`

where K: [ComparableTo](../model/trait.ComparableTo.md)\<\<M as [Model](../model/trait.Model.md)\>::[Key](../model/trait.Model.md#associatedtype.Key)\>,

Returns the model whose key is `key`, or an error when no row has the key.

<a id="errors-36"></a>

##### [§](#errors-36)Errors

Returns [`ModelNotFound`](../model/struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when no row has the key. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find_many"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#395)

#### `pub fn find_many<K>( &self, keys: K, ) -> impl Future<Output = Result<Vec<M>, Error>> + Send + use<M, K>`

where K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<\<M as [Model](../model/trait.Model.md)\>::[Key](../model/trait.Model.md#associatedtype.Key)\> + [IntoExpr](trait.IntoExpr.md),

Returns the models whose keys are in `keys`, in the order the database returns them.

<a id="errors-37"></a>

##### [§](#errors-37)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.pluck-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#423)

#### `pub fn pluck<C, T>( &self, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<Vec<T>, Error>> + Send>>`

where C: QueryTable\<M\>, T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Returns one column of every matching row, as the column’s type.

An `Option` column returns `None` for each NULL. On a union of model queries, the values come from the combined rows, after the union’s ordering, limit, and offset. A query of a `#[belongs_to_many]` relation’s related models may also pluck a column of the relation’s [`JoinRow`](../model/trait.JoinRow.md "trait laravel::model::JoinRow"), such as `Membership::expires_at`.

``` rust
let slugs = Post::query().filter(Post::featured.eq(true)).pluck(Post::slug).await?;
```

<a id="errors-38"></a>

##### [§](#errors-38)Errors

Returns an error when the connection can’t be resolved, the query fails, or a value can’t be decoded.

<a id="method.value-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#449)

#### `pub fn value<C, T>( &self, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where C: QueryTable\<M\>, T: [Decode](trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Returns the first row’s value of one column, as the column’s type, or `None` when no row matches.

An `Option` column returns `Some(None)` when the value is NULL. Like [`pluck`](#method.pluck "method laravel::db::Builder::pluck"), it also accepts a join row’s column.

``` rust
let slug = Post::query().filter(Post::id.eq(1)).value(Post::slug).await?;
```

<a id="errors-39"></a>

##### [§](#errors-39)Errors

Returns an error when the connection can’t be resolved, the query fails, or a value can’t be decoded.

<a id="method.sole-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#466)

#### `pub fn sole(&self) -> impl Future<Output = Result<M, Error>> + Send + use<M>`

Returns the only matching model, or an error when no row or several rows match.

<a id="errors-40"></a>

##### [§](#errors-40)Errors

Returns [`RecordNotFound`](struct.RecordNotFound.md "struct laravel::db::RecordNotFound"), which responds with a `404`, when no row matches. Returns [`MultipleRecordsFound`](struct.MultipleRecordsFound.md "struct laravel::db::MultipleRecordsFound"), which responds with a `500`, when several rows match. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.select_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#488)

#### `pub fn select_column(self, column: impl IntoColumn) -> Builder`

Selects a single column or aggregate expression from this query, returning a table query that can be passed to [`Column::is_in`](../model/struct.Column.md#method.is_in "method laravel::model::Column::is_in") or any column comparison as a subquery.

``` rust
let average = Post::query().select_column(Post::votes.avg());
let popular = Post::query().filter(Post::votes.gt(average)).get().await?;
```

<a id="impl-Builder%3CM%3E-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#517)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

where M: [Model](../model/trait.Model.md),

<a id="method.cursor-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#526)

#### `pub fn cursor(&self) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams the matching models from one query, without loading them all into memory.

<a id="errors-41"></a>

##### [§](#errors-41)Errors

Returns an error when the query loads relations, because `cursor` reads one row at a time. Use [`Self::lazy_by_id`](#method.lazy_by_id "method laravel::db::Builder::lazy_by_id") to load relations instead. It also returns the same errors as [`Builder::cursor`](#method.cursor "method laravel::db::Builder::cursor").

<a id="method.chunk-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#543)

#### `pub fn chunk( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models, fetched with a limit and an offset.

Like [`Builder::chunk`](#method.chunk "method laravel::db::Builder::chunk"), the query needs an `order_by`.

<a id="errors-42"></a>

##### [§](#errors-42)Errors

Returns the same errors as [`Builder::chunk`](#method.chunk "method laravel::db::Builder::chunk").

<a id="method.chunk_by_id-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#573)

#### `pub fn chunk_by_id( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models ordered by their integer key.

Each page starts after the last key of the previous page, so the pages stay correct when the loop body updates or deletes rows. The method replaces the query’s ordering.

``` rust
use laravel::stream::TryStreamExt;

let mut pages = User::query().filter(User::active.eq(false)).chunk_by_id(100);

while let Some(users) = pages.try_next().await? {
    for user in users {
        user.delete().await?;
    }
}
```

<a id="errors-43"></a>

##### [§](#errors-43)Errors

Returns the same errors as [`Builder::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id"), and an error when the key isn’t an integer.

<a id="method.chunk_by_id_desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#584)

#### `pub fn chunk_by_id_desc( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models like [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id"), but from the largest key down, so the newest rows come first.

<a id="errors-44"></a>

##### [§](#errors-44)Errors

Returns the same errors as [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.lazy_by_id-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#594)

#### `pub fn lazy_by_id( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams models one at a time, fetched in pages of `size` like [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="errors-45"></a>

##### [§](#errors-45)Errors

Returns the same errors as [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.lazy_by_id_desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#619)

#### `pub fn lazy_by_id_desc( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams models one at a time from the largest key down, fetched in pages of `size` like [`Self::chunk_by_id_desc`](#method.chunk_by_id_desc "method laravel::db::Builder::chunk_by_id_desc").

``` rust
use laravel::stream::TryStreamExt;

let mut newest_first = Post::query().lazy_by_id_desc(500);

while let Some(post) = newest_first.try_next().await? {
    println!("{}", post.title);
}
```

<a id="errors-46"></a>

##### [§](#errors-46)Errors

Returns the same errors as [`Self::chunk_by_id`](#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="impl-Builder%3CM%3E-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#650)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

where M: [Model](../model/trait.Model.md),

Methods that load and filter by a model’s relations.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#669)

#### `pub fn with(self, relations: impl IntoEager<M>) -> Builder<M>`

Loads `relations` into the models that the query returns, with one query for each level of each relation.

Pass a relation method, such as `User::posts`, an [`Eager`](../model/struct.Eager.md "struct laravel::model::Eager") built from one, or a tuple of them, such as `(User::posts, User::roles)`:

``` rust
let users = User::query().with((User::posts, User::roles)).get().await?;

let titles: Vec<&str> = users[0].posts.iter().map(|post| post.title.as_str()).collect();
```

<a id="method.with_count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#689)

#### `pub fn with_count(self, relations: impl IntoCount<M>) -> Builder<M>`

Counts the related rows of a relation, or of each relation in a tuple, without loading them.

The relation field’s `count()` returns the number, which is 0 or 1 for `BelongsTo` and `HasOne`:

``` rust
let user = User::query().with_count(User::posts).find_or_fail(1).await?;
let posts: u64 = user.posts.count();
```

<a id="method.with_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#708)

#### `pub fn with_exists(self, relations: impl IntoCount<M>) -> Builder<M>`

Checks whether each model has related rows of a relation, or of each relation in a tuple, without loading them.

The relation field’s `exists()` returns the answer:

``` rust
let user = User::query().with_exists(User::posts).find_or_fail(1).await?;
let has_posts: bool = user.posts.exists();
```

<a id="method.with_sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#748)

#### `pub fn with_sum<R, C, T>(self, relation: R, column: Column<C, T>) -> Builder<M>`

where R: [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>\>::[Related](../model/trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](../model/trait.Numeric.md),

Adds up `column` over each model’s related rows, without loading them.

The relation field’s `sum(column)` returns the total, which is 0 when the model has no related rows. Integers add up to an `i64`, floats to an `f64`, and decimals to a `Decimal`:

``` rust
let user = User::query().with_sum(User::posts, Post::votes).find_or_fail(1).await?;
let votes: i64 = user.posts.sum(Post::votes);
```

A constrained relation, such as `User::posts.query(|posts| ..)`, adds up only the rows that its clauses keep. For a `#[belongs_to_many]` relation with a join row, the column may also be a column of the join row.

The column must be a numeric column of the related model:

[ⓘ](struct.Builder.md)

``` rust
let query = User::query().with_sum(User::posts, Post::title);
```

[ⓘ](struct.Builder.md)

``` rust
let query = User::query().with_sum(User::posts, User::votes);
```

<a id="method.with_max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#780)

#### `pub fn with_max<R, C, T>(self, relation: R, column: Column<C, T>) -> Builder<M>`

where R: [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>\>::[Related](../model/trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](../model/trait.Ordered.md),

Picks the largest value of `column` among each model’s related rows, without loading them.

The relation field’s `max(column)` returns the value, or `None` when no related row has a value:

``` rust
let user = User::query()
    .with_max(User::posts, Post::created_at)
    .find_or_fail(1)
    .await?;

let latest: Option<Timestamp> = user.posts.max(Post::created_at);
```

<a id="method.with_min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#796)

#### `pub fn with_min<R, C, T>(self, relation: R, column: Column<C, T>) -> Builder<M>`

where R: [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>\>::[Related](../model/trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](../model/trait.Ordered.md),

Picks the smallest value of `column` among each model’s related rows, without loading them.

The relation field’s `min(column)` returns the value, or `None` when no related row has a value. It works like [`with_max`](#method.with_max "method laravel::db::Builder::with_max").

<a id="method.with_avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#811)

#### `pub fn with_avg<R, C, T>(self, relation: R, column: Column<C, T>) -> Builder<M>`

where R: [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](../model/trait.IntoAggregate.md)\<M\>\>::[Related](../model/trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](../model/trait.Numeric.md),

Averages `column` over each model’s related rows, without loading them.

The relation field’s `avg(column)` returns the average as an `f64`, like [`Builder::avg`](#method.avg "method laravel::db::Builder::avg"), or `None` when no related row has a value.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#827)

#### `pub fn has<R>(self, relation: R) -> Builder<M>`

where R: [IntoHas](../model/trait.IntoHas.md)\<M\>,

Keeps the models that have at least one related row.

A `#[morph_to]` relation, such as `Comment::commentable`, has a related row when the row it refers to exists. `Comment::commentable.of::<Post>()` has one only when that row is a post.

<a id="method.has_where"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#849)

#### `pub fn has_where<R>( self, relation: R, condition: impl IntoCondition, ) -> Builder<M>`

where R: [IntoHas](../model/trait.IntoHas.md)\<M\>, \<R as [IntoHas](../model/trait.IntoHas.md)\<M\>\>::[Related](../model/trait.IntoHas.md#associatedtype.Related): [Model](../model/trait.Model.md),

Keeps the models that have at least one related row that meets `condition`:

``` rust
let users = User::query()
    .has_where(User::posts, Post::votes.gt(10) & Post::comments.exists())
    .get()
    .await?;
```

A `#[morph_to]` relation accepts the condition through one of the models it may refer to, as in `has_where(Comment::commentable.of::<Post>(), ..)`.

<a id="method.doesnt_have"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#855)

#### `pub fn doesnt_have<R>(self, relation: R) -> Builder<M>`

where R: [IntoHas](../model/trait.IntoHas.md)\<M\>,

Keeps the models that have no related row.

<a id="method.doesnt_have_where"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#879)

#### `pub fn doesnt_have_where<R>( self, relation: R, condition: impl IntoCondition, ) -> Builder<M>`

where R: [IntoHas](../model/trait.IntoHas.md)\<M\>, \<R as [IntoHas](../model/trait.IntoHas.md)\<M\>\>::[Related](../model/trait.IntoHas.md#associatedtype.Related): [Model](../model/trait.Model.md),

Keeps the models that have no related row that meets `condition`. A model with no related rows at all also stays in the results:

``` rust
let unpopular = User::query()
    .doesnt_have_where(User::posts, Post::votes.gt(10))
    .get()
    .await?;
```

A `#[morph_to]` relation accepts the condition through one of the models it may refer to, as in `doesnt_have_where(Comment::commentable.of::<Post>(), ..)`. That query keeps the comments on a post that doesn’t meet the condition or no longer exists, and skips the comments on other models.

<a id="impl-Builder%3CM%3E-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#541)

### impl\<M\> [Builder](struct.Builder.md)\<M\>

where M: [Model](../model/trait.Model.md),

Methods that update every row a model query matches.

<a id="method.update-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#570)

#### `pub fn update(&self) -> <M as Model>::MassUpdate`

Starts an update of every row that the query matches, without loading the rows.

Set the columns with the model’s setters, then await the update to get the number of rows it changed. The update also sets `updated_at`, unless a setter does. It runs no hooks and dispatches no events. [`update!`](super::update) builds the same update from a struct literal.

``` rust
let featured: u64 = Post::query()
    .filter(Post::votes.gt(100))
    .update()
    .featured(true)
    .await?;
```

When the query joins other tables, such as a `#[belongs_to_many]` relation’s query, or orders, limits, or offsets, the update changes the rows whose keys the query selects.

<a id="errors-47"></a>

##### [§](#errors-47)Errors

Returns an error when the query has a `having` or a union, or when the query fails. A setter’s value fails the same way it does in a model’s update, such as a password that can’t be hashed.

<a id="method.update_values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#602)

#### `pub fn update_values( &self, values: Values, ) -> impl Future<Output = Result<u64, Error>> + use<M>`

Updates every row that the query matches with `values`, and returns the number of rows it changed.

The compiler doesn’t check the columns and values in `values`. Use this method for writes that the model’s setters can’t express, such as one key of a JSON column or a value that SQL computes. It sets `updated_at` unless `values` does. It runs no hooks and dispatches no events, and it handles joins and subqueries like [`update`](#method.update "method laravel::db::Builder::update"). Empty `values` run no query.

``` rust
use laravel::db::{col, values};

Post::query()
    .filter(Post::votes.gt(100))
    .update_values(values! { "options->theme": "dark", score: col("votes") * 2 })
    .await?;
```

<a id="errors-48"></a>

##### [§](#errors-48)Errors

Returns the same errors as [`update`](#method.update "method laravel::db::Builder::update"), and an error when the database rejects a column or a value.

<a id="method.delete-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#633)

#### `pub fn delete(&self) -> impl Future<Output = Result<u64, Error>> + use<M>`

Deletes every row that the query matches, without loading the rows, and returns the number of deleted rows.

The delete runs no hooks and dispatches no events. When the query joins other tables, filters with a subquery, orders, limits, or offsets, it deletes the rows whose keys the query selects, like [`update`](#method.update "method laravel::db::Builder::update"). Examples include a `#[belongs_to_many]` relation’s query and `Post::query().oldest(Post::created_at).limit(1000)`.

``` rust
let deleted: u64 = user.posts().filter(Post::votes.lt(-10)).delete().await?;
```

<a id="errors-49"></a>

##### [§](#errors-49)Errors

Returns an error when the query has a `having` or a union, or when the query fails.

<a id="method.increment-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#644)

#### `pub fn increment<T>( &self, column: Column<M, T>, amount: T, ) -> <M as Model>::MassUpdate`

where T: [Add](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html)\<Output = T\> + [IntoExpr](trait.IntoExpr.md),

Starts an update that adds `amount` to `column` in every row the query matches, as `column = column + amount`.

<a id="errors-50"></a>

##### [§](#errors-50)Errors

Returns the same errors as [`update`](#method.update "method laravel::db::Builder::update").

<a id="method.decrement-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#657)

#### `pub fn decrement<T>( &self, column: Column<M, T>, amount: T, ) -> <M as Model>::MassUpdate`

where T: [Sub](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html)\<Output = T\> + [IntoExpr](trait.IntoExpr.md),

Starts an update that subtracts `amount` from `column` in every row the query matches, as `column = column - amount`.

<a id="errors-51"></a>

##### [§](#errors-51)Errors

Returns the same errors as [`update`](#method.update "method laravel::db::Builder::update").

<a id="impl-Builder-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#7)

### `impl Builder`

<a id="method.paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#43)

#### `pub fn paginate<T>(&self, per_page: u64) -> Paginate<Paginator<T>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Count the matching rows, then fetch the requested page of `per_page` rows and map each row with [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow").

The page number comes from the current request’s `page` query parameter, and a `per_page` of 0 fetches 1 row per page. When no row matches, `paginate` runs only the count. Order the query so that each row appears on exactly one page.

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow, serde::Serialize)]
struct User {
    id: i64,
    name: String,
}

let users = db::table("users")
    .filter(col("active").eq(true))
    .order_by("name")
    .paginate::<User>(15)
    .await?;

let admins = db::table("users")
    .order_by("name")
    .paginate::<User>(15)
    .page_name("admins")
    .await?;
```

<a id="errors-52"></a>

##### [§](#errors-52)Errors

Fails when the query’s connection can’t be resolved, when a query fails, or when a row doesn’t map into `T`.

<a id="method.simple_paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#58)

#### `pub fn simple_paginate<T>(&self, per_page: u64) -> Paginate<SimplePaginator<T>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Fetch the requested page of `per_page` rows and map each row with [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow"), without counting every matching row.

`simple_paginate` fetches one row more than the page holds, to learn whether another page follows. It reads the page number from the request, as [`Self::paginate`](#method.paginate "method laravel::db::Builder::paginate") does.

<a id="errors-53"></a>

##### [§](#errors-53)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.cursor_paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#98)

#### `pub fn cursor_paginate<T>(&self, per_page: u64) -> Paginate<CursorPaginator<T>>`

where T: [FromRow](trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Fetch the page of `per_page` rows after the current request’s `cursor` query parameter, and map each row with [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow").

A page’s cursor holds the values of the ordered columns of its last row, so the next page starts after that row without counting or skipping rows. Rows inserted while a reader pages through the results don’t shift the pages.

Order the query by columns that can’t be NULL and that together hold a different value for each row, such as `created_at` and then `id`, and select those columns. An ordered column may be a select alias. If the request has no cursor, or its text isn’t a cursor of this ordering, the query fetches the first page.

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow, serde::Serialize)]
struct Post {
    id: i64,
    title: String,
}

let posts = db::table("posts")
    .order_by(col("id").desc())
    .cursor_paginate::<Post>(15)
    .await?;
```

<a id="errors-54"></a>

##### [§](#errors-54)Errors

Fails when the query has no `order_by`, orders by an expression that isn’t a column or an alias, doesn’t select an ordered column, or has a `union`. Also fails when a fetched row holds NULL in an ordered column, when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-BuilderInternals-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#123)

### impl\<M\> [BuilderInternals](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/db/builder/internals/trait.BuilderInternals.html) for [Builder](struct.Builder.md)\<M\>

<a id="method.filters"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#124)

#### `fn filters(&self) -> &[Condition]`

The conditions of the query’s `where` clause, which it ANDs together.

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#128)

#### `fn driver(&self) -> Result<Driver, Error>`

The driver of the connection the query would run on now. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/db/builder/internals/trait.BuilderInternals.html#tymethod.driver)

<a id="impl-ChildrenQuery%3CP%3E-for-Builder%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#999)

### impl\<P, N\> [ChildrenQuery](../model/trait.ChildrenQuery.md)\<P\> for [Builder](struct.Builder.md)\<N\>

where P: [Model](../model/trait.Model.md), N: [Model](../model/trait.Model.md),

<a id="impl-Clone-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#178)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Builder](struct.Builder.md)\<M\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#179)

#### `fn clone(&self) -> Builder<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-ComparableList%3CT%3E-for-Builder"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#684)

### impl\<T\> [ComparableList](../model/trait.ComparableList.md)\<T\> for [Builder](struct.Builder.md)

<a id="impl-ComparableTo%3CT%3E-for-Builder"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#714)

### impl\<T\> [ComparableTo](../model/trait.ComparableTo.md)\<T\> for [Builder](struct.Builder.md)

A `db::table` query that selects one column, as a subquery. The database, not the compiler, checks the column’s type.

<a id="impl-Debug-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#190)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Builder](struct.Builder.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#191)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#859)

### impl\<P, N\> [IntoChildren](../model/trait.IntoChildren.md)\<P, [Builder](struct.Builder.md)\<N\>\> for [Factory](../model/struct.Factory.md)\<N\>

where P: [Model](../model/trait.Model.md) + \_\_Has\<N\>, N: [Model](../model/trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#871)

### impl\<P, N\> [IntoChildren](../model/trait.IntoChildren.md)\<P, [Builder](struct.Builder.md)\<N\>\> for [Many](../model/struct.Many.md)\<N\>

where P: [Model](../model/trait.Model.md) + \_\_HasMany\<N\>, N: [Model](../model/trait.Model.md),

<a id="impl-IntoExpr-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1594)

### impl\<M\> [IntoExpr](trait.IntoExpr.md) for [Builder](struct.Builder.md)\<M\>

A query in a value position becomes a subquery that returns one value.

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1595)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

<a id="impl-IntoList-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1748)

### impl\<M\> [IntoList](trait.IntoList.md) for [Builder](struct.Builder.md)\<M\>

<a id="impl-IntoSync%3CM%3E-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#183)

### impl\<M\> [IntoSync](../search/trait.IntoSync.md)\<M\> for [Builder](struct.Builder.md)\<M\>

where M: [Searchable](../search/trait.Searchable.md),

<a id="impl-RelationQuery-for-Builder%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#357)

### impl\<N\> [RelationQuery](../model/trait.RelationQuery.md) for [Builder](struct.Builder.md)\<N\>

where N: [Model](../model/trait.Model.md),

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#358)

#### `type Related = N`

The model that the query returns.
