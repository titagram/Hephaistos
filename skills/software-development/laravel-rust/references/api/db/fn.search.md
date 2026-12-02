> Laravel Rust 0.1.4 · `laravel::db::search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.search.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#145)

[laravel](../index.md)::[db](index.md)

# Function search 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#145)

``` rust
pub fn search(
    columns: impl IntoIterator,
    terms: impl Into<String>,
) -> Searchwhere
    <impl IntoIterator as IntoIterator>::Item: IntoColumn,
```

Search `columns` for `terms` with a full-text search, as a condition for `filter`.

The columns need a full-text index. PostgreSQL, MySQL, and MariaDB run the search, each with its own index and matching rules, and a query with a search fails on SQLite. Without the index, PostgreSQL reads every row and MySQL fails with error 1191.

Filtering by a search doesn’t order the rows. To put the most relevant rows first, also pass the search to `order_by`.

``` rust
use laravel::db;

let developers = db::table("users").filter(db::search(["bio"], "web developer"));
let search = db::search(["title", "body"], "rust -java").websearch();
let articles = db::table("articles").filter(search.clone()).order_by(search);
```
