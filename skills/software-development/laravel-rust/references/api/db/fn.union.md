> Laravel Rust 0.1.4 · `laravel::db::union` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.union.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#93)

[laravel](../index.md)::[db](index.md)

# Function union 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#93)

``` rust
pub fn union<M>(queries: impl IntoIterator<Item = Builder<M>>) -> Builder<M>
```

Combine the rows of `queries` and remove duplicate rows.

Each query keeps its own ordering, limit, and offset. The clauses you add to the union apply to the combined rows. A union with no queries fails when it runs.

The queries must select the same number of columns. When they are model queries, the union returns models and loads the relations of the first query.

``` rust
use laravel::db::{self, col};

let no_first_name = db::table("users").filter(col("first_name").is_null());
let no_last_name = db::table("users").filter(col("last_name").is_null());

let users = db::union([no_first_name, no_last_name]).order_by("id");
```
