> Laravel Rust 0.1.4 · `laravel::db::col` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.col.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#25)

[laravel](../index.md)::[db](index.md)

# Function col 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#25)

``` rust
pub fn col(name: impl AsRef<str>) -> Expr
```

Name a column, such as `col("email")`, `col("users.email")`, or `col("users.*")`, or a path into a JSON column, such as `col("options->theme")` or `col("options->languages[0]")`.

The query always quotes column names, so a name never runs as SQL. JSON path keys may contain only letters, digits, `_`, and `-`. A query with any other key fails when it runs.

``` rust
use laravel::db::col;

let recent = col("updated_at").gt(col("created_at"));
let featured = col("status").eq("featured") | col("votes").ge(100);
let total = col("price") * col("quantity");
```
