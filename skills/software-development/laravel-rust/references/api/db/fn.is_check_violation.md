> Laravel Rust 0.1.4 · `laravel::db::is_check_violation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.is_check_violation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#292)

[laravel](../index.md)::[db](index.md)

# Function is_check_violation 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#292)

``` rust
pub fn is_check_violation(error: &Error) -> bool
```

Return whether `error` is a `CHECK` constraint violation from the database.
