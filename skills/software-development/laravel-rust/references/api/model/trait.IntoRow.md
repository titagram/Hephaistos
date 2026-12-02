> Laravel Rust 0.1.4 · `laravel::model::IntoRow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoRow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#545)

[laravel](../index.md)::[model](index.md)

# Trait IntoRow 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#545)

``` rust
pub trait IntoRow<M>: Sendwhere
    M: Model,{ }
```

A row of model `M` for [`insert`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::model) and [`upsert`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::model).

The row is either a row from [`row!`](super::row) or a struct that derives [`Fill`](trait.Fill.md "trait laravel::model::Fill"). Both methods set the timestamps and run no hooks.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoRow%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#550)

### impl\<M, F\> [IntoRow](trait.IntoRow.md)\<M\> for F

where M: [Model](trait.Model.md), F: [Fill](trait.Fill.md)\<M\>,
