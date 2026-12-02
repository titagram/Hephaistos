> Laravel Rust 0.1.4 · `laravel::db::FromRow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/derive.FromRow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#23)

[laravel](../index.md)::[db](index.md)

# Derive Macro FromRow 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#23)

``` rust
#[derive(FromRow)]
{
    // Attributes available to this derive:
    #[db]
}
```

Derive [`FromRow`](trait.FromRow.md "trait laravel::db::FromRow") for a struct with named fields, mapping each field from the column with the same name.

`#[db(rename = "column")]` reads a field from a column with another name. `#[db(json)]` decodes a JSON column into a field that implements `Deserialize`. Each field’s type must implement [`Decode`](trait.Decode.md "trait laravel::db::Decode"). Mapping ignores extra columns. A missing column, a NULL in a field that isn’t an `Option`, or a value of another type returns an error.

This derive maps rows for `db::query!`, [`AnyQuery`](enum.AnyQuery.md "enum laravel::db::AnyQuery"), and the query builder. `SQLx`’s own `query_as` needs `SQLx`’s `FromRow` trait instead.

``` rust
use laravel::db;

#[derive(db::FromRow)]
struct Subscriber {
    id: i64,
    #[db(rename = "email_address")]
    email: String,
    #[db(json)]
    tags: Vec<String>,
}

let subscribers = db::query!("SELECT id, email_address, tags FROM subscribers")
    .select_as::<Subscriber>()
    .await?;
```
