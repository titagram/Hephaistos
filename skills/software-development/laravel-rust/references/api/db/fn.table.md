> Laravel Rust 0.1.4 · `laravel::db::table` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.table.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#54)

[laravel](../index.md)::[db](index.md)

# Function table 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#54)

``` rust
pub fn table(source: impl Into<Source>) -> Builder
```

Start a query on a table of the default connection.

The query resolves its connection when it runs, not when you build it. It therefore runs on the connection that `db::using_connection` selects, and inside any transaction that is open at that point.

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow)]
struct User {
    id: i64,
    name: String,
}

let users: Vec<User> = db::table("users")
    .filter(col("active").eq(true) & col("votes").gt(100))
    .order_by(col("created_at").desc())
    .limit(10)
    .get()
    .await?;
```
