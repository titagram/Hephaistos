> Laravel Rust 0.1.4 · `laravel::model::ChildrenQuery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ChildrenQuery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#987)

[laravel](../index.md)::[model](index.md)

# Trait ChildrenQuery 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#987)

``` rust
pub trait ChildrenQuery<P>: RelationQuerywhere
    P: Model,{ }
```

A query that a relation of `P` returns, through which [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has") writes related models.

The query is either a model query or a [`ManyToMany`](struct.ManyToMany.md "struct laravel::model::ManyToMany").

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#1012)

### impl\<P, N, J\> [ChildrenQuery](trait.ChildrenQuery.md)\<P\> for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="impl-ChildrenQuery%3CP%3E-for-Builder%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#999)

### impl\<P, N\> [ChildrenQuery](trait.ChildrenQuery.md)\<P\> for [Builder](../db/struct.Builder.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md),
