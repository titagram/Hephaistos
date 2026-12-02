> Laravel Rust 0.1.4 · `laravel::db::random` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.random.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#125)

[laravel](../index.md)::[db](index.md)

# Function random 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#125)

``` rust
pub fn random() -> Expr
```

Return a random number for each row, which sorts the rows in random order when you pass it to `order_by`.

``` rust
use laravel::db;

let shuffled = db::table("quotes").order_by(db::random()).limit(3);
```
