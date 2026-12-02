> Laravel Rust 0.1.4 · `laravel::db::Embed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/derive.Embed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#43)

[laravel](../index.md)::[db](index.md)

# Derive Macro Embed 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#43)

``` rust
#[derive(Embed)]
```

Derive [`Embed`](trait.Embed.md "trait laravel::db::Embed") for a struct that a model stores in several columns of its table.

In this example, a `Money` struct is stored in the `total_amount` and `total_currency` columns, and the model field marked `#[embed]` holds it:

``` rust
use laravel::db;
use laravel::model::{create, model, update};

#[derive(Clone, Debug, PartialEq, serde::Serialize, db::Embed)]
pub struct Money {
    pub amount: i64,
    pub currency: String,
}

#[model]
pub struct Order {
    pub id: i64,
    #[embed]
    pub total: Money,
}

let price = Money { amount: 1500, currency: "USD".into() };
let mut order = create!(Order { total: price.clone() }).await?;

let large = Order::query().filter(Order::total.amount.gt(1000)).get().await?;
let same = Order::query().filter(Order::total.eq(&price)).get().await?;

update!(order { total: Money { amount: 2000, ..price } }).await?;
```

Each column’s name is the model field’s name, an underscore, and the struct field’s name, such as `total_amount`. `#[embed(prefix = "price")]` uses `price` instead of the model field’s name, so the columns are `price_amount` and `price_currency`. `#[embed(prefix = "")]` drops the prefix and the underscore, so the columns are `amount` and `currency`.

The derive also adds a struct of typed columns, such as `MoneyColumns<M>`, which is the type of `Order::total`. Its fields are [`model::Column`](../model/struct.Column.md "struct laravel::model::Column")s, and its `eq` method compares every column.

Setting the field in [`create!`](../model/macro.create.md), [`update!`](../model/macro.update.md), or a [`Fill`](../model/trait.Fill.md "trait laravel::model::Fill") struct writes each of its columns. An update writes only the columns that changed. In `create!`, a struct literal creates a related model, so wrap the value in parentheses, as in `total: (Money { .. })`.

Each field of the struct must be a column type that binds and decodes, such as a `String`, a number, an `Option`, or a struct that derives `laravel::Newtype`. A struct with generic parameters or no fields is a compile error.

`create!` checks that a `#[embed]` field has a value, as it does for a required column:

[ⓘ](derive.Embed.md)

``` rust
create!(Order { number: "A-1" }).await?;
```
