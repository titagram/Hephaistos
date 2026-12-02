> Laravel Rust 0.1.4 · `laravel::model::IntoMorph` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoMorph.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#982)

[laravel](../index.md)::[model](index.md)

# Trait IntoMorph 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#982)

``` rust
pub trait IntoMorph<E>where
    E: Morph,{ }
```

A model that a `#[morph_to]` relation’s setter accepts, such as `&post` in `create!(Comment { commentable: &post, .. })`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoMorph%3CE%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#987)

### impl\<E, N\> [IntoMorph](trait.IntoMorph.md)\<E\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
