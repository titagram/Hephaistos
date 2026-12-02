> Laravel Rust 0.1.4 · `laravel::prelude::Newtype` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/derive.Newtype.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#38)

[laravel](../index.md)::[prelude](index.md)

# Derive Macro Newtype 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#38)

``` rust
#[derive(Newtype)]
```

Derive support for a struct with one field, such as `struct Email(String)`, as the value of its field.

A form field of the struct accepts and validates the same input as its field. A route parameter reads the same way. With the `database` feature, the database stores the struct as the value of its field, so the struct reads and writes the same column type that its field would. Wrap the struct in `Option` for a nullable column.

The derived struct works in more places, depending on its field and the traits it implements:

- A struct over a `String` works with the `like`, `starts_with`, `ends_with`, and `contains` filters of a model’s typed column.
- A struct that implements `Add` and `Sub` takes `+=` and `-=` in `update!`.
- A struct over a key type, such as `i64` or `Uuid`, that implements `Eq`, `Hash`, `Display`, and `Deserialize` can be a model’s key. The model gets its values as it would for a key of the field’s type.

``` rust
use laravel::db;

#[derive(laravel::Newtype)]
struct Email(String);

let email = Email("taylor@laravel.com".into());
db::query!("INSERT INTO users (email) VALUES ({email})").insert().await?;

let user = db::query!("SELECT email FROM users LIMIT 1").select_one().await?;
if let Some(user) = user {
    let email: Email = user.try_get("email")?;
}
```

Decoding builds the struct from the stored value directly, so checks in the struct’s own constructors don’t run on a value the database already holds.

A struct with more than one field is a compile error. Derive `db::Json` to store one as JSON:

[ⓘ](derive.Newtype.md)

``` rust
#[derive(laravel::Newtype)]
struct Money { cents: i64, currency: String }
```
