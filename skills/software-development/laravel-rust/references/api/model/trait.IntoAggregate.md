> Laravel Rust 0.1.4 · `laravel::model::IntoAggregate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoAggregate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#487)

[laravel](../index.md)::[model](index.md)

# Trait IntoAggregate 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#487)

``` rust
pub trait IntoAggregate<M>where
    M: Model,{
    type Related: Model;
}
```

The relation whose rows [`Builder::with_sum`](../db/struct.Builder.md#method.with_sum "method laravel::db::Builder::with_sum"), [`Builder::with_max`](../db/struct.Builder.md#method.with_max "method laravel::db::Builder::with_max"), [`Builder::with_min`](../db/struct.Builder.md#method.with_min "method laravel::db::Builder::with_min"), and [`Builder::with_avg`](../db/struct.Builder.md#method.with_avg "method laravel::db::Builder::with_avg") compute over.

The relation is a relation method such as `User::posts`, or an [`Eager`](struct.Eager.md "struct laravel::model::Eager") built from one with `query`. A `#[morph_to]` relation refers to one row, so it has nothing to compute over.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#489)

#### `type Related: Model`

The model the relation returns.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#495)

### impl\<M, N\> [IntoAggregate](trait.IntoAggregate.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="associatedtype.Related-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#496)

#### `type Related = N`

<a id="impl-IntoAggregate%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#503)

### impl\<M, Q, F\> [IntoAggregate](trait.IntoAggregate.md)\<M\> for F

where M: [Model](trait.Model.md), Q: \_\_Counts, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="associatedtype.Related-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#504)

#### `type Related = <Q as RelationQuery>::Related`
