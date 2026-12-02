> Laravel Rust 0.1.4 · `laravel::db::transaction_with_attempts` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.transaction_with_attempts.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1014)

[laravel](../index.md)::[db](index.md)

# Function transaction_with_attempts 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1014)

``` rust
pub fn transaction_with_attempts<T, F>(
    attempts: u32,
    callback: F,
) -> impl Future<Output = Result<T, Error>>where
    F: AsyncFnOnce(&mut AnyTransaction<'_>) -> Result<T, Error> + Clone,
```

Run `callback` in a transaction on the default connection, and run it again from the start when the database cancels the transaction for a deadlock or serialization failure.

`attempts` counts the first attempt. Each attempt calls a fresh clone of `callback`, so the closure must be `Clone`. See [`Connection::transaction_with_attempts`](struct.Connection.md#method.transaction_with_attempts "method laravel::db::Connection::transaction_with_attempts") for the errors that retry.

``` rust
use laravel::db;

let id = 42_i64;

db::transaction_with_attempts(3, async |tx| {
    db::query!(tx, "UPDATE accounts SET balance = balance + 1 WHERE id = {id}")
        .update()
        .await?;

    Ok(())
})
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when `attempts` is 0, the default connection can’t be resolved, an error doesn’t retry, or the last attempt fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
