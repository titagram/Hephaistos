> Laravel Rust 0.1.4 · `laravel::db::connection_for` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.connection_for.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#893)

[laravel](../index.md)::[db](index.md)

# Function connection_for 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#893)

``` rust
pub fn connection_for<DB>(name: &str) -> Result<Connection<DB>, Error>where
    DB: Backend,
```

Return a handle to the connection registered under `name` on the `SQLx` backend `DB`, without opening it. See [`default_connection_for`](fn.default_connection_for.md "fn laravel::db::default_connection_for") for an example.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when `name` isn’t registered, or the connection uses another backend.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
