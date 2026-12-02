> Laravel Rust 0.1.4 · `laravel::db::all` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.all.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#320)

[laravel](../index.md)::[db](index.md)

# Function all 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#320)

``` rust
pub fn all(conditions: impl IntoIterator) -> Conditionwhere
    <impl IntoIterator as IntoIterator>::Item: IntoCondition,
```

Return a condition that holds when every one of `conditions` holds. It skips `None` items, and a list with no conditions matches every row.

``` rust
use laravel::db::{self, col};

let complete = db::all(["name", "email"].map(|column| !col(column).is_null()));
```
