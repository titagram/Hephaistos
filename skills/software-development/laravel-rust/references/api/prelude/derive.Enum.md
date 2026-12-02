> Laravel Rust 0.1.4 · `laravel::prelude::Enum` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/derive.Enum.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#33)

[laravel](../index.md)::[prelude](index.md)

# Derive Macro Enum 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#33)

``` rust
#[derive(Enum)]
```

Derive support for a fieldless enum as a model column, a form field, and a query value.

The enum must implement Serde’s `Serialize` and `Deserialize`. Each variant reads and writes as its Serde name, so `rename`, `rename_all`, and `alias` apply. Validation rules such as `one_of` and `distinct` compare a variant by its Serde name, whichever alias the request sent. With the `database` feature, the enum also binds in queries and decodes from a text column.

``` rust
use laravel::db;

#[derive(serde::Serialize, serde::Deserialize, laravel::Enum)]
#[serde(rename_all = "snake_case")]
enum Status { Pending, Active }

let status = Status::Active;
db::query!("INSERT INTO users (status) VALUES ({status})").insert().await?;

let user = db::query!("SELECT status FROM users LIMIT 1").select_one().await?;
if let Some(user) = user {
    let status: Status = user.try_get("status")?;
}
```

A variant with fields is a compile error. To store an enum with data in a JSON column, derive `db::Json` instead:

[ⓘ](derive.Enum.md)

``` rust
#[derive(serde::Serialize, serde::Deserialize, laravel::Enum)]
enum Status { Active { id: i64 } }
```
