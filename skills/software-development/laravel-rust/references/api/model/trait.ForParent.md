> Laravel Rust 0.1.4 · `laravel::model::ForParent` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ForParent.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#549)

[laravel](../index.md)::[model](index.md)

# Trait ForParent 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#549)

``` rust
pub trait ForParent<N>where
    N: Model,{ }
```

A parent that [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_") gives every row.

The parent is a model, a reference to one, or a factory, which creates one model for the rows of each `create`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ForParent%3CN%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#560)

### impl\<N\> [ForParent](trait.ForParent.md)\<N\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ForParent%3CN%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#566)

### impl\<N\> [ForParent](trait.ForParent.md)\<N\> for [Factory](struct.Factory.md)\<N\>

where N: [Model](trait.Model.md),

<a id="impl-ForParent%3CN%3E-for-N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#554)

### impl\<N\> [ForParent](trait.ForParent.md)\<N\> for N

where N: [Model](trait.Model.md),
