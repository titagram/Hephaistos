> Laravel Rust 0.1.4 · `laravel::db::Embed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.Embed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/embed.rs#15)

[laravel](../index.md)::[db](index.md)

# Trait Embed 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/embed.rs#15)

``` rust
pub trait Embed:
    Sized
    + Clone
    + Send
    + Sync
    + 'static {
    type Of<M: 'static>: ColumnsOf<M, Value = Self>;
}
```

A struct whose fields are columns of a model’s table, re-exported here beside its derive. A struct whose fields are columns of a model’s table.

A model field marked `#[embed]` holds the struct. Derive the trait with [`#[derive(db::Embed)]`](derive.Embed.md "derive laravel::db::Embed").

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Of"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/embed.rs#19)

#### `type Of<M: 'static>: ColumnsOf<M, Value = Self>`

The typed columns of a model field that holds the struct, such as `Order::total`.

The value has a [`Column`](../model/struct.Column.md "struct laravel::model::Column") for each of the struct’s fields, such as `Order::total.amount`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
