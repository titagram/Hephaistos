> Laravel Rust 0.1.4 · `laravel::db::begin` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.begin.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#927)

[laravel](../index.md)::[db](index.md)

# Function begin 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#927)

``` rust
pub fn begin() -> impl Future<Output = Result<AnyTransaction<'static>, Error>>
```

Begin a transaction on the default connection’s writer, which you commit or roll back yourself.

Dropping the transaction without committing it rolls it back. Prefer [`transaction`](fn.transaction.md "fn laravel::db::transaction"), which commits and rolls back for you. See [`Transaction`](struct.Transaction.md "struct laravel::db::Transaction") for how other queries join a transaction you manage.

``` rust
use laravel::db;

let mut transaction = db::begin().await?;

db::query!(transaction, "INSERT INTO notes (body) VALUES ('Keep this note')")
    .insert()
    .await?;

transaction.commit().await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when the default connection can’t be resolved, a writer connection can’t be acquired, or the database can’t begin the transaction.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
