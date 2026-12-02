> Laravel Rust 0.1.4 · `laravel::db::is_foreign_key_violation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.is_foreign_key_violation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#283)

[laravel](../index.md)::[db](index.md)

# Function is_foreign_key_violation 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#283)

``` rust
pub fn is_foreign_key_violation(error: &Error) -> bool
```

Return whether `error` is a foreign key constraint violation from the database, such as referencing a missing parent row or deleting a row that another table still references.
