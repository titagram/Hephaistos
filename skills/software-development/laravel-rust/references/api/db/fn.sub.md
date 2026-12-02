> Laravel Rust 0.1.4 · `laravel::db::sub` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.sub.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#70)

[laravel](../index.md)::[db](index.md)

# Function sub 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#70)

``` rust
pub fn sub<M>(query: Builder<M>, alias: impl Into<String>) -> Source
```

Use a query as a table named `alias`, which you may pass to [`table`](fn.table.md "fn laravel::db::table") or to a join.

``` rust
use laravel::db::{self, col};

let latest = db::table("posts")
    .select(("user_id", col("created_at").max().alias("last_posted_at")))
    .group_by(["user_id"]);

let authors = db::table("users")
    .join(db::sub(latest, "latest"), col("latest.user_id").eq(col("users.id")));
```
