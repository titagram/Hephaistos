> Laravel Rust 0.1.4 · `laravel::db::vector` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.vector.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#60)

[laravel](../index.md)::[db](index.md)

# Function vector 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#60)

``` rust
pub fn vector(embedding: &[f32]) -> Expr
```

Turn an embedding into a vector value that you may store in a vector column. Vector values work on PostgreSQL with the pgvector extension and on MariaDB 11.7 or later.

``` rust
use laravel::db::{self, values};

let embedding: Vec<f32> = vec![0.12, -0.53, 0.88];
let row = values! { title: "Napa Valley wineries", embedding: db::vector(&embedding) };

let missing: Option<Vec<f32>> = None;
let cleared = values! { embedding: missing.as_deref().map(db::vector) };
```
