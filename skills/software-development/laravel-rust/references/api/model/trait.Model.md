> Laravel Rust 0.1.4 · `laravel::model::Model` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Model.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#109)

[laravel](../index.md)::[model](index.md)

# Trait Model 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#109)

``` rust
pub trait Model:
    Sized
    + Hooks
    + FromRow
    + FillTarget<Values = Assignments<Self>>
    + Clone
    + Send
    + Sync
    + 'static {
    type Key: ModelKey;
    type Create: From<CreateBuilder<Self>> + Into<CreateBuilder<Self>> + IntoFuture<Output = Result<Self, Error>> + Send;
    type MassUpdate: From<MassUpdateBuilder<Self>> + IntoFuture<Output = Result<u64, Error>> + Send;

    const META: Meta<Self>;
}
```

A struct whose values are rows of a table.

The [`#[model]`](https://docs.rs/laravel-rust/0.1.4/laravel/model/model) attribute implements this trait.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.META"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#116)

#### `const META: Meta<Self>`

The model’s table, key, and columns.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#113)

#### `type Key: ModelKey`

The type of the model’s key.

<a id="associatedtype.Create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#119)

#### `type Create: From<CreateBuilder<Self>> + Into<CreateBuilder<Self>> + IntoFuture<Output = Result<Self, Error>> + Send`

The builder that `create` returns, such as `PostCreate`, which has a setter for each column.

<a id="associatedtype.MassUpdate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#123)

#### `type MassUpdate: From<MassUpdateBuilder<Self>> + IntoFuture<Output = Result<u64, Error>> + Send`

The builder that a model query’s `update` returns, such as `PostMassUpdate`, which has a setter for each column.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
