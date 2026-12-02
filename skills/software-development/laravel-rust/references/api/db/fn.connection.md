> Laravel Rust 0.1.4 · `laravel::db::connection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.connection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#844)

[laravel](../index.md)::[db](index.md)

# Function connection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#844)

``` rust
pub fn connection(name: &str) -> Result<AnyConnection, Error>
```

Return a handle to the connection registered under `name`, without opening it.

``` rust
use laravel::db;

let reporting = db::connection("reporting")?;
let month = "2026-10";

let totals = db::query!(
    reporting,
    "SELECT region, SUM(total) FROM sales WHERE month = {month} GROUP BY region"
)
.select()
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when `name` isn’t registered, or its driver’s Cargo feature isn’t enabled.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
