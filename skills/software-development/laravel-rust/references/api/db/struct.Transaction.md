> Laravel Rust 0.1.4 · `laravel::db::Transaction` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Transaction.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#162)

[laravel](../index.md)::[db](index.md)

# Struct Transaction 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#162)

``` rust
pub struct Transaction<'c, DB>where
    DB: Backend,{ /* private fields */ }
```

A transaction on one writer connection of a `SQLx` backend, or a savepoint inside one.

Dropping a transaction you haven’t committed or rolled back rolls it back. Queries on the same connection that don’t go through the transaction join it while this task runs its closure or [`scope`](#method.scope "method laravel::db::Transaction::scope"), and they take turns with queries through it. Begin, commit, and roll back with these methods, not with SQL such as `COMMIT`.

``` rust
let mut transaction = connection.begin().await?;

transaction
    .query("INSERT INTO notes (body) VALUES (?)")
    .bind("Keep this note")
    .insert()
    .await?;

let mut savepoint = transaction.begin().await?;

savepoint
    .query("INSERT INTO notes (body) VALUES (?)")
    .bind("Discard this note")
    .insert()
    .await?;

savepoint.rollback().await?;
transaction.commit().await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#178)

### impl\<'c, DB\> [Transaction](struct.Transaction.md)\<'c, DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#221)

#### `pub fn query(&mut self, sql: impl SqlSafeStr) -> Query<'_, DB>`

Start a raw SQL query on this transaction’s connection, with the backend’s own placeholders. The query borrows the transaction until it runs or drops.

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#235)

#### `pub fn driver(&self) -> Driver`

Return the transaction’s SQL dialect, which tells MySQL and MariaDB apart.

<a id="method.level"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#245)

#### `pub fn level(&self) -> usize`

Return the nesting level: 1 for a root transaction, and 2 or more for a savepoint.

<a id="method.begin"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#260)

#### `pub async fn begin(&mut self) -> Result<Transaction<'_, DB>, Error>`

Begin a savepoint inside this transaction. Committing the savepoint releases it, and its writes commit with the outer transaction. Rolling it back undoes only its own writes.

Dropping the returned future before it resolves leaves this transaction unusable, so roll it back instead of continuing.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the transaction is no longer usable, the database can’t create the savepoint, or a [`before_starting_transaction`](struct.DatabaseManager.md#method.before_starting_transaction "method laravel::db::DatabaseManager::before_starting_transaction") guard rejects it.

<a id="method.native"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#293)

#### `pub async fn native(&mut self) -> Result<NativeConnection<'_, DB>, Error>`

Lock the transaction’s native `SQLx` connection, for features this module doesn’t wrap.

Queries on the native connection skip query listeners and sticky-read tracking. While the returned guard lives, a query that joins the transaction fails instead of waiting for the guard, so drop the guard before running other queries in the transaction.

``` rust
let mut tx = connection.begin().await?;

laravel::db::sqlx::query("INSERT INTO notes (body) VALUES ('Written natively')")
    .execute(&mut *tx.native().await?)
    .await?;

tx.commit().await?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the transaction is no longer usable, a savepoint begun inside it is still open, or a cursor is reading from its connection.

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#333)

#### `pub async fn scope<T, F>(&mut self, callback: F) -> Result<T, Error>`

where F: [AsyncFnOnce](https://doc.rust-lang.org/nightly/core/ops/async_function/trait.AsyncFnOnce.html)(&mut [Transaction](struct.Transaction.md)\<'\_, DB\>) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>,

Run `callback` inside this transaction without committing it, returning the callback’s value.

While the callback runs, [`db::after_commit`](fn.after_commit.md "fn laravel::db::after_commit") and queries on this connection that don’t go through `tx` belong to this transaction. You still commit or roll back afterward.

``` rust
let mut tx = connection.begin().await?;

tx.scope(async |tx| {
    tx.query("INSERT INTO notes (body) VALUES (?)").bind("A note").insert().await?;

    laravel::db::after_commit(|| async {
        // Notify the note's followers...
        Ok(())
    })
    .await?;

    Ok(())
})
.await?;

tx.commit().await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the callback’s error, without rolling back.

<a id="method.after_commit"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#363)

#### `pub async fn after_commit<F, Fut>(&self, callback: F) -> Result<(), Error>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run `callback` once the outermost transaction commits. A rollback discards it. Unlike [`db::after_commit`](fn.after_commit.md "fn laravel::db::after_commit"), this works outside [`scope`](#method.scope "method laravel::db::Transaction::scope").

``` rust
let tx = connection.begin().await?;

tx.after_commit(|| async {
    // Send the order confirmation email...
    Ok(())
})
.await?;

tx.commit().await?;
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the transaction, or one enclosing it, has rolled back. When the transaction has already committed, `callback` runs right away and this method returns its error.

<a id="method.commit"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#380)

#### `pub async fn commit(self) -> Result<(), Error>`

Commit the transaction, or release the savepoint. A root commit then runs its after-commit work. Writes still count as writes for sticky reads afterward.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the database can’t commit or release the savepoint, or when a savepoint begun inside this one is still open, which leaves the transaction unusable. An [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError") means the commit succeeded and after-commit work failed, so don’t run the transaction again.

<a id="method.rollback"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#464)

#### `pub async fn rollback(self) -> Result<(), Error>`

Roll back the transaction or savepoint and discard its after-commit work. Its writes still count as writes for sticky reads.

When an interrupted statement or a lost connection left the transaction unusable, this method discards the connection without sending a rollback, so nothing confirms what the server did with the transaction.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the database can’t roll back, or when a savepoint begun inside this one is still open, which leaves the transaction unusable.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#169)

### impl\<DB\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Transaction](struct.Transaction.md)\<'\_, DB\>

where DB: [Backend](trait.Backend.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/transaction.rs#170)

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
