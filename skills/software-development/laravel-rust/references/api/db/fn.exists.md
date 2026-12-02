> Laravel Rust 0.1.4 · `laravel::db::exists` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.exists.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#290)

[laravel](../index.md)::[db](index.md)

# Function exists 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#290)

``` rust
pub fn exists<M>(query: Builder<M>) -> Condition
```

Return a condition that holds when `query` returns at least one row.

``` rust
use laravel::db::{self, col};

let orders = db::table("orders").filter(col("orders.user_id").eq(col("users.id")));
let customers = db::table("users").filter(db::exists(orders));
```
