> Laravel Rust 0.1.4 · `laravel::db::Json` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/derive.Json.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#28)

[laravel](../index.md)::[db](index.md)

# Derive Macro Json 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#28)

``` rust
#[derive(Json)]
```

Derive binding a serializable type as JSON, and decoding it from a JSON column.

A type that implements only `Serialize` binds but doesn’t decode. When it also implements `Deserialize`, it works as a [`FromRow`](derive.FromRow.md "derive laravel::db::FromRow") field and with `try_get`.

``` rust
use laravel::db;

#[derive(serde::Serialize, db::Json)]
struct Preferences { theme: String }

let preferences = Preferences { theme: "dark".into() };
db::query!("INSERT INTO users (preferences) VALUES ({preferences})").insert().await?;
```
