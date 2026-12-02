> Laravel Rust 0.1.4 · `laravel::model::Fill` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/derive.Fill.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#74)

[laravel](../index.md)::[model](index.md)

# Derive Macro Fill 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#74)

``` rust
#[derive(Fill)]
{
    // Attributes available to this derive:
    #[fill]
    #[fills]
}
```

Derives [`Fill`](trait.Fill.md "trait laravel::model::Fill"), which fills a model’s columns from a struct’s fields of the same names.

A create’s or an update’s `fill` takes the struct, and so does `..input` in [`create!`](macro.create.md "macro laravel::model::create") and [`update!`](macro.update.md "macro laravel::model::update"). `#[fills(User)]` names the model. It may also name a [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow"), such as `#[fills(Membership)]`. Then `..input` fills the join row’s values in \[`joined!`\], and `fill` fills them on the join row’s values builder.

Each field fills the model’s column of the same name, or the column that `#[fill(column = "..")]` names. A field marked `#[fill(skip)]` fills no column. A field with no matching column, or with a type that can’t fill the column, is a compile error. A `String` or [`Password`](../hash/struct.Password.md "struct laravel::hash::Password") field fills a [`PasswordHash`](../hash/struct.PasswordHash.md "struct laravel::hash::PasswordHash") column with its hash. A [`Sometimes`](../validation/enum.Sometimes.md "enum laravel::validation::Sometimes") field fills its column only when the request sent the field.

A reference to the struct fills the same columns with clones of the fields, so the struct stays usable, as in `..&input`. The reference implements `Fill` when the struct is `Sync` and every filled field is `Clone`.

``` rust
#[laravel::input(fills = User)]
pub struct Register {
    #[validate(required, max_length(255))]
    pub name: String,
    #[validate(required, email)]
    #[fill(column = "email")]
    pub address: String,
    #[validate(required, min_length(8))]
    pub password: String,
    #[fill(skip)]
    pub newsletter: bool,
}
```

[ⓘ](derive.Fill.md)

``` rust
#[derive(Fill)]
#[fills(User)]
pub struct Rename {
    pub nickname: String,
}
```
