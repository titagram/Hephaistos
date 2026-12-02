> Laravel Rust 0.1.4 · `laravel::db::default_connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.default_connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#802)

[laravel](../index.md)::[db](index.md)

# Function default_connection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#802)

``` rust
pub fn default_connection() -> Result<AnyConnection, Error>
```

Return a handle to the default connection, without opening it. Inside [`using_connection`](fn.using_connection.md "fn laravel::db::using_connection"), this is the connection that call names.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when the default name isn’t registered, or its driver’s Cargo feature isn’t enabled.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
