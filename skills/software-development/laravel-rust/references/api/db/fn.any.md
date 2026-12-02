> Laravel Rust 0.1.4 · `laravel::db::any` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.any.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#303)

[laravel](../index.md)::[db](index.md)

# Function any 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#303)

``` rust
pub fn any(conditions: impl IntoIterator) -> Conditionwhere
    <impl IntoIterator as IntoIterator>::Item: IntoCondition,
```

Return a condition that holds when any of `conditions` holds. It skips `None` items, and a list with no conditions matches no rows.

``` rust
use laravel::db::{self, col};

let term = "%taylor%";
let matches = db::any(["name", "email", "phone"].map(|column| col(column).like(term)));
```
