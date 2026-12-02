> Laravel Rust 0.1.4 · `laravel::db::is_lost_connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.is_lost_connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#322)

[laravel](../index.md)::[db](index.md)

# Function is_lost_connection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#322)

``` rust
pub fn is_lost_connection(error: &Error) -> bool
```

Return whether `error` means the connection broke, or reached a server that can’t serve it, such as a primary demoted to a read-only replica. Authentication and SQL errors return `false`.
