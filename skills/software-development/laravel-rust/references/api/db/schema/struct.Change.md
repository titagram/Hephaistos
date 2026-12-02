> Laravel Rust 0.1.4 · `laravel::db::schema::Change` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Change.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#310)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Change 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#310)

``` rust
pub struct Change<'a> { /* private fields */ }
```

A schema change that a [`Schema`](struct.Schema.md "struct laravel::db::schema::Schema") method returns.

The change runs when you `.await` it, and [`Self::to_sql`](#method.to_sql "method laravel::db::schema::Change::to_sql") returns its statements without running them. If a modifier doesn’t apply to its column’s type, such as `.unsigned()` on a string, awaiting the change fails with an error that names the modifier and the column.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#326)

### `impl Change<'_>`

<a id="method.to_sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#358)

#### `pub fn to_sql(&self) -> Result<Vec<String>, Error>`

Return the statements that this change runs, in order, for review and tests.

``` rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::db::DatabaseManager;

let db = DatabaseManager::new(&Database::default(), "/tmp")
    .connect(ConnectionConfig::new("sqlite::memory:"))?;

let sql = db.schema().create("tags", |table| {
    table.id();
    table.string("name").unique();
}).to_sql()?;

assert_eq!(sql, [
    "create table `tags` (`id` integer primary key autoincrement not null, `name` varchar not null)",
    "create unique index `tags_name_unique` on `tags` (`name`)",
]);
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the change can’t compile for the database, such as a vector column on SQLite. On SQLite, also returns an error when the change rebuilds the table, renames an index, or drops a column, because those changes read the table’s current definition when they run.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#316)

### `impl Debug for Change<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#317)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#373)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Change](struct.Change.md)\<'a\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#374)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#375)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<(), Error>> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#377)

#### `fn into_future(self) -> <Change<'a> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
