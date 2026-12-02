> Laravel Rust 0.1.4 · `laravel::db::default_connection_for` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.default_connection_for.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#878)

[laravel](../index.md)::[db](index.md)

# Function default_connection_for 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#878)

``` rust
pub fn default_connection_for<DB>() -> Result<Connection<DB>, Error>where
    DB: Backend,
```

Return a handle to the default connection on the `SQLx` backend `DB`, without opening it.

``` rust
use laravel::db::{self, sqlx::{Postgres, Row}};

let connection = db::default_connection_for::<Postgres>()?;

let rows = connection
    .query("SELECT name FROM users WHERE tags @> $1")
    .bind(vec!["beta"])
    .select()
    .await?;

for row in rows {
    let name: String = row.try_get("name")?;
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error when the default name isn’t registered, or the connection uses another backend.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
