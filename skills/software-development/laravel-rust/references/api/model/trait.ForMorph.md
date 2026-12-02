> Laravel Rust 0.1.4 · `laravel::model::ForMorph` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ForMorph.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#636)

[laravel](../index.md)::[model](index.md)

# Trait ForMorph 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#636)

``` rust
pub trait ForMorph<E>where
    E: Morph,{ }
```

A parent that [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_") gives every row through a `#[morph_to]` relation.

The parent is a reference to a model that the `#[morph]` enum `E` lists, or a factory for one.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ForMorph%3CE%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#652)

### impl\<E, N\> [ForMorph](trait.ForMorph.md)\<E\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ForMorph%3CE%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#658)

### impl\<E, N\> [ForMorph](trait.ForMorph.md)\<E\> for [Factory](struct.Factory.md)\<N\>

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),
