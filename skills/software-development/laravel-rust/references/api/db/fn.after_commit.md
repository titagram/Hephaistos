> Laravel Rust 0.1.4 · `laravel::db::after_commit` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.after_commit.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#417)

[laravel](../index.md)::[db](index.md)

# Function after_commit 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/db/callbacks.rs#417)

``` rust
pub async fn after_commit<F, Fut>(callback: F) -> Result<(), Error>where
    F: FnOnce() -> Fut + Send + 'static,
    Fut: Future<Output = Result<(), Error>> + Send + 'static,
```

Runs `callback` once the current transaction commits, or right away when no transaction is open.

The current transaction is the innermost one whose closure or [`scope`](super::Transaction::scope) this task is running, on any connection. Inside a savepoint, the work waits for the outermost transaction to commit. A rollback, or a failed attempt of [`transaction_with_attempts`](super::transaction_with_attempts), discards the work. Work started with `task::background` never belongs to a transaction, so it runs right away.

After the commit, the work runs in a task of its own, so it finishes even if the caller stops waiting, and graceful shutdown waits for it. A transaction’s work runs in the order it was registered, after the work of the transactions nested in it. If one callback fails or panics, the callbacks after it don’t run, and the transaction returns an [`AfterCommitError`](struct.AfterCommitError.md "struct laravel::db::AfterCommitError").

The work lives in memory, so it’s lost if the process exits before it runs. For work that must not be lost, dispatch a job instead.

``` rust
use laravel::db;

let user_id = 42_i64;

db::after_commit(move || async move {
    tracing::info!(user_id, "Order placed");

    Ok(())
})
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns `callback`’s error when the callback runs right away, and returns an error when the current transaction has already rolled back.
