> Laravel Rust 0.1.4 · `laravel::db::listen` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.listen.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1039)

[laravel](../index.md)::[db](index.md)

# Function listen 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1039)

``` rust
pub fn listen(callback: impl Fn(&QueryInfo) + Send + Sync + 'static)
```

Call `callback` after each successful query on every connection, including the begins, commits, rollbacks, and savepoints of transactions.

The callback receives the query’s [`QueryInfo`](struct.QueryInfo.md "struct laravel::db::QueryInfo"), which hides each bound value unless the query bound it with `bind_visible`. Register listeners once, such as in a `booted` callback. Listeners don’t see native `SQLx` queries.

``` rust
laravel::db::listen(|query| {
    tracing::debug!(connection = %query.connection, sql = %query.sql, elapsed = ?query.elapsed);
});
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
