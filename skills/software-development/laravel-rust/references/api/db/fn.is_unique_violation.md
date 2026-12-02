> Laravel Rust 0.1.4 · `laravel::db::is_unique_violation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.is_unique_violation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#276)

[laravel](../index.md)::[db](index.md)

# Function is_unique_violation 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#276)

``` rust
pub fn is_unique_violation(error: &Error) -> bool
```

Return whether `error` is a database’s unique constraint violation, such as a duplicate email address.

``` rust
use laravel::db;

let email = "taylor@example.com";

match db::query!("INSERT INTO subscribers (email) VALUES ({email})").insert().await {
    Ok(_) => {}
    Err(error) if db::is_unique_violation(&error) => {
        // Already subscribed...
    }
    Err(error) => return Err(error),
}
```
