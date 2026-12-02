> Laravel Rust 0.1.4 · `laravel::model::Eager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Eager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#379)

[laravel](../index.md)::[model](index.md)

# Struct Eager 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#379)

``` rust
pub struct Eager<M, N>where
    M: Model,
    N: Model,{ /* private fields */ }
```

A relation to load into the models of a query, with the clauses of its own query.

Build one with [`Relation::with`](trait.Relation.md#method.with "method laravel::model::Relation::with") or [`Relation::query`](trait.Relation.md#method.query "method laravel::model::Relation::query"). When `with` or `load` names one relation more than once, one query loads it. That query loads the nested relations of every mention, and uses the clauses of the last mention that has clauses.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#384)

### impl\<M, N\> [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#403)

#### `pub fn with(self, relations: impl IntoEager<N>) -> Eager<M, N>`

Also loads `relations`, one relation or a tuple of them, into each related model.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when one of `relations` isn’t a relation method that `#[model]` generated.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#409)

#### `pub fn query( self, clauses: impl FnOnce(Builder<N>) -> Builder<N>, ) -> Eager<M, N>`

Adds clauses to the related query, like [`Relation::query`](trait.Relation.md#method.query "method laravel::model::Relation::query").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1590)

### impl\<M, N\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1591)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#495)

### impl\<M, N\> [IntoAggregate](trait.IntoAggregate.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#496)

#### `type Related = N`

The model the relation returns.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#519)

### impl\<M, N\> [IntoCount](trait.IntoCount.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#512)

### impl\<M, N\> [IntoEager](trait.IntoEager.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),
