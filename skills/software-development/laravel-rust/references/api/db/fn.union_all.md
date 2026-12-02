> Laravel Rust 0.1.4 · `laravel::db::union_all` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.union_all.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#107)

[laravel](../index.md)::[db](index.md)

# Function union_all 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder.rs#107)

``` rust
pub fn union_all<M>(queries: impl IntoIterator<Item = Builder<M>>) -> Builder<M>
```

Combine the rows of `queries`, keeping duplicate rows. Otherwise it works as [`union`](fn.union.md "fn laravel::db::union") does.

``` rust
use laravel::db::{self, col};

let largest = db::table("orders").order_by(col("total").desc()).limit(3);
let smallest = db::table("orders").order_by("total").limit(3);

let extremes = db::union_all([largest, smallest]);
```
