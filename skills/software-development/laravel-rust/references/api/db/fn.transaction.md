> Laravel Rust 0.1.4 · `laravel::db::transaction` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.transaction.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#973)

[laravel](../index.md)::[db](index.md)

# Function transaction 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#973)

``` rust
pub fn transaction<T, F>(callback: F) -> impl Future<Output = Result<T, Error>>where
    F: AsyncFnOnce(&mut AnyTransaction<'_>) -> Result<T, Error>,
```

Run `callback` in a transaction on the default connection, returning the callback’s value.

The transaction commits when the callback returns `Ok`, and rolls back when it returns an error. Every query on the connection joins the transaction while the callback runs, including ones that don’t go through `tx`. Inside another transaction on the same connection, the callback runs in a savepoint, so an error rolls back only its own writes.

The transaction runs one statement at a time, so queries started together with `join!` take turns on its connection. While one `join!` branch runs a nested transaction, queries from the other branches fail, because they would otherwise run inside its savepoint. When a query is canceled before the database answers, such as by a timeout, it may or may not have run, so the transaction rejects later queries and rolls back.

``` rust
use laravel::db;

let order_id = db::transaction(async |tx| {
    let id = db::query!(tx, "INSERT INTO orders (total) VALUES (100) RETURNING id")
        .insert_returning_id()
        .await?;

    db::query!(tx, "INSERT INTO audits (subject) VALUES ('order')").insert().await?;

    Ok(id)
})
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns the callback’s error after rolling back. Also returns an error when the default connection can’t be resolved, the transaction can’t begin, commit, or roll back, or [`after_commit`](fn.after_commit.md "fn laravel::db::after_commit") work fails after the commit. That last error is an [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError"), and the data stays committed.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
