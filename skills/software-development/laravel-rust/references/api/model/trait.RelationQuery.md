> Laravel Rust 0.1.4 · `laravel::model::RelationQuery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.RelationQuery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#331)

[laravel](../index.md)::[model](index.md)

# Trait RelationQuery 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#331)

``` rust
pub trait RelationQuery {
    type Related: Model;
}
```

The query that a relation method returns, which is a model query, or a [`ManyToMany`](struct.ManyToMany.md "struct laravel::model::ManyToMany") for a `#[belongs_to_many]` relation.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#333)

#### `type Related: Model`

The model that the query returns.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-RelationQuery-for-Builder%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#357)

### impl\<N\> [RelationQuery](trait.RelationQuery.md) for [Builder](../db/struct.Builder.md)\<N\>

where N: [Model](trait.Model.md),

<a id="associatedtype.Related-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#358)

#### `type Related = N`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#365)

### impl\<P, N, J\> [RelationQuery](trait.RelationQuery.md) for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="associatedtype.Related-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#366)

#### `type Related = N`
