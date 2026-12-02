> Laravel Rust 0.1.4 · `laravel::db::using_connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.using_connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1065)

[laravel](../index.md)::[db](index.md)

# Function using_connection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#1065)

``` rust
pub async fn using_connection<F>(
    name: impl Into<String>,
    future: F,
) -> <F as Future>::Outputwhere
    F: Future,
```

Run `future` with `name` as its default connection.

Every query inside `future` that doesn’t name a connection uses `name`, including queries from the query builder and models. To learn which tasks inherit the override, see [`DatabaseManager::using_connection`](struct.DatabaseManager.md#method.using_connection "method laravel::db::DatabaseManager::using_connection").

``` rust
use laravel::db;

db::using_connection("tenant_42", async {
    let count = db::query!("SELECT COUNT(*) FROM projects").scalar::<i64>().await?;

    Ok::<_, laravel::Error>(())
})
.await?;
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
