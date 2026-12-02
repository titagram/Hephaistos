> Laravel Rust 0.1.4 · `laravel::model::IntoParent` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoParent.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#625)

[laravel](../index.md)::[model](index.md)

# Trait IntoParent 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#625)

``` rust
pub trait IntoParent<N>: Sendwhere
    N: Model,{ }
```

A value that a create builder’s `#[belongs_to]` setter accepts.

The value is the related model, by value or by reference, a create builder for one, or a factory for one. The create creates a parent from a builder or a factory first.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoParent%3CN%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#666)

### impl\<N\> [IntoParent](trait.IntoParent.md)\<N\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoParent%3CM%3E-for-Factory%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#266)

### impl\<M\> [IntoParent](trait.IntoParent.md)\<M\> for [Factory](struct.Factory.md)\<M\>

where M: [Model](trait.Model.md),

<a id="impl-IntoParent%3CN%3E-for-N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#660)

### impl\<N\> [IntoParent](trait.IntoParent.md)\<N\> for N

where N: [Model](trait.Model.md),
