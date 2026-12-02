> Laravel Rust 0.1.4 · `laravel::model::Fill` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Fill.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#47)

[laravel](../index.md)::[model](index.md)

# Trait Fill 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#47)

``` rust
pub trait Fill<M>: Sendwhere
    M: FillTarget,{ }
```

A struct whose fields hold column values for model `M`, which the `fill` method of a create or an update sets.

`M` may also be a [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow"), whose values `joined!(Membership { ..input })` fills. Derive the trait with [`#[derive(Fill)]`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::Fill).

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Fill%3CM%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#69)

### impl\<M, T\> [Fill](trait.Fill.md)\<M\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where M: FillTarget, T: FillRef\<M\> + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#600)

### impl\<M\> [Fill](trait.Fill.md)\<M\> for [Replica](struct.Replica.md)\<'\_, M\>

where M: [Model](trait.Model.md),
