> Laravel Rust 0.1.4 · `laravel::model::IntoCreate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoCreate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#524)

[laravel](../index.md)::[model](index.md)

# Trait IntoCreate 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#524)

``` rust
pub trait IntoCreate<M>: Sendwhere
    M: Model,{ }
```

A value that a create of model `M` accepts.

The value is either a struct that derives [`Fill`](trait.Fill.md "trait laravel::model::Fill") or a create builder, such as `Post::create().title("Hello")` or `create!(Post { title: "Hello" })`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoCreate%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#529)

### impl\<M, F\> [IntoCreate](trait.IntoCreate.md)\<M\> for F

where M: [Model](trait.Model.md), F: [Fill](trait.Fill.md)\<M\>,
