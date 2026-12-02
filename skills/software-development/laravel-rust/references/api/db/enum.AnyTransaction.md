> Laravel Rust 0.1.4 · `laravel::db::AnyTransaction` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.AnyTransaction.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#40)

[laravel](../index.md)::[db](index.md)

# Enum AnyTransaction 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#40)

``` rust
#[non_exhaustive]pub enum AnyTransaction<'c> {
    Postgres(Transaction<'c, Postgres>),
    MySql(Transaction<'c, MySql>),
    Sqlite(Transaction<'c, Sqlite>),
}
```

A transaction, or a savepoint inside one, on a connection of any enabled backend.

[`db::transaction`](fn.transaction.md "fn laravel::db::transaction") passes one to its callback, and [`db::begin`](fn.begin.md "fn laravel::db::begin") returns one. Dropping a transaction you haven’t committed or rolled back rolls it back. It behaves as [`Transaction`](struct.Transaction.md "struct laravel::db::Transaction") does.

``` rust
use laravel::db;

let connection = db::default_connection()?;

connection
    .transaction(async |tx| {
        let name = "Taylor";
        db::query!(tx, "INSERT INTO users (name) VALUES ({name})").insert().await?;

        db::after_commit(|| async {
            // Send the welcome email...
            Ok(())
        })
        .await?;

        Ok(())
    })
    .await?;
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Postgres"></a>

### Postgres([Transaction](struct.Transaction.md)\<'c, [Postgres](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Postgres.html)\>)

A managed PostgreSQL transaction.

<a id="variant.MySql"></a>

### MySql([Transaction](struct.Transaction.md)\<'c, [MySql](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.MySql.html)\>)

A managed MySQL transaction.

<a id="variant.Sqlite"></a>

### Sqlite([Transaction](struct.Transaction.md)\<'c, [Sqlite](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Sqlite.html)\>)

A managed SQLite transaction.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#59)

### `impl AnyTransaction<'_>`

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#63)

#### `pub fn query(&mut self, sql: impl SqlSafeStr) -> AnyQuery<'_>`

Start a raw SQL query on this transaction’s connection, with the backend’s own placeholders. The query borrows the transaction until it runs or drops.

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#69)

#### `pub fn driver(&self) -> Driver`

Return the transaction’s SQL dialect, for SQL that differs between databases.

<a id="method.level"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#80)

#### `pub fn level(&self) -> usize`

Return the nesting level: 1 for a root transaction, and 2 or more for a savepoint.

<a id="method.begin"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#90)

#### `pub async fn begin(&mut self) -> Result<AnyTransaction<'_>, Error>`

Begin a savepoint inside this transaction. See [`Transaction::begin`](struct.Transaction.md#method.begin "method laravel::db::Transaction::begin").

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the transaction is no longer usable, the database can’t create the savepoint, or a `before_starting_transaction` guard rejects it.

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#100)

#### `pub async fn scope<T, F>(&mut self, callback: F) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [AnyTransaction](enum.AnyTransaction.md)\<'\_\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>,

Run `callback` inside this transaction without committing it, returning the callback’s value. See [`Transaction::scope`](struct.Transaction.md#method.scope "method laravel::db::Transaction::scope").

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the callback’s error, without rolling back.

<a id="method.after_commit"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#113)

#### `pub async fn after_commit<F, Fut>(&self, callback: F) -> Result<(), Error>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run `callback` once the outermost transaction commits. A rollback discards it. See [`Transaction::after_commit`](struct.Transaction.md#method.after_commit "method laravel::db::Transaction::after_commit").

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when the transaction, or one enclosing it, has rolled back.

<a id="method.commit"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#128)

#### `pub async fn commit(self) -> Result<(), Error>`

Commit the transaction, or release the savepoint. A root commit then runs its after-commit work.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the database can’t commit or release the savepoint. An [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError") means the commit succeeded and after-commit work failed, so don’t run the transaction again.

<a id="method.rollback"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#138)

#### `pub async fn rollback(self) -> Result<(), Error>`

Roll back the transaction or savepoint and discard its after-commit work.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the database can’t roll back, or when a savepoint begun inside this one is still open.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#69)

### `impl AnyTransaction<'_>`

<a id="method.schema"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema.rs#80)

#### `pub fn schema(&mut self) -> Schema<'_>`

Return a [`Schema`](schema/struct.Schema.md "struct laravel::db::schema::Schema") that creates, changes, and inspects tables in this transaction. On MySQL and MariaDB, a schema change commits the transaction.

``` rust
tx.schema().alter("users", |table| {
    table.string("nickname").nullable();
}).await?;
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#38)

### impl\<'c\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [AnyTransaction](enum.AnyTransaction.md)\<'c\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#38)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Transaction](struct.Transaction.md)\<'c, [MySql](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.MySql.html)\>\> for [AnyTransaction](enum.AnyTransaction.md)\<'c\>

Available on **crate feature `database-mysql`** only.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

#### `fn from(value: Transaction<'c, MySql>) -> AnyTransaction<'c>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Transaction](struct.Transaction.md)\<'c, [Postgres](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Postgres.html)\>\> for [AnyTransaction](enum.AnyTransaction.md)\<'c\>

Available on **crate feature `database-postgres`** only.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

#### `fn from(value: Transaction<'c, Postgres>) -> AnyTransaction<'c>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

### impl\<'c\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Transaction](struct.Transaction.md)\<'c, [Sqlite](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/struct.Sqlite.html)\>\> for [AnyTransaction](enum.AnyTransaction.md)\<'c\>

Available on **crate feature `database-sqlite`** only.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/transaction.rs#52)

#### `fn from(value: Transaction<'c, Sqlite>) -> AnyTransaction<'c>`

Converts to this type from the input type.
