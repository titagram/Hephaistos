> Laravel Rust 0.1.4 · `laravel::search::without_syncing` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/fn.without_syncing.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#80)

[laravel](../index.md)::[search](index.md)

# Function without_syncing 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#80)

``` rust
pub async fn without_syncing<T>(
    callback: impl AsyncFnOnce() -> Result<T, Error>,
) -> Result<T, Error>
```

Run `callback` without syncing model writes to their indexes, such as in a seeder that imports afterward, and return what it returns.

A write inside a transaction syncs when the transaction commits, and a write made inside `callback` stays unsynced even when the commit comes after `callback` returns, as in `db:seed`, which runs the seeders in a transaction.

Other listeners of model events still run. Work that `callback` spawns with `tokio::spawn` still syncs. [`sync`](fn.sync.md "fn laravel::search::sync") still syncs inside `callback`, because you call it on purpose.

``` rust
search::without_syncing(async || {
    create!(Post { title: "Hello" }).await?;
    Ok(())
})
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns the error that `callback` returns.
