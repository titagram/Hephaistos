> Laravel Rust 0.1.4 · `laravel::model::IntoMorphParent` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoMorphParent.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1003)

[laravel](../index.md)::[model](index.md)

# Trait IntoMorphParent 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1003)

``` rust
pub trait IntoMorphParent<E>: Sendwhere
    E: Morph,{ }
```

A value that a create builder’s `#[morph_to]` setter accepts.

The value is a reference to a model that the `#[morph]` enum lists, a create builder for one, or a factory for one, as in `create!(Comment { commentable: Post::factory(), .. })`. The create creates a parent from a builder or a factory first.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoMorphParent%3CE%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1046)

### impl\<E, N\> [IntoMorphParent](trait.IntoMorphParent.md)\<E\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoMorphParent%3CE%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1052)

### impl\<E, N\> [IntoMorphParent](trait.IntoMorphParent.md)\<E\> for [Factory](struct.Factory.md)\<N\>

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),
