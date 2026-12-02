> Laravel Rust 0.1.4 · `laravel::model::IntoModels` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoModels.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#753)

[laravel](../index.md)::[model](index.md)

# Trait IntoModels 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#753)

``` rust
pub trait IntoModels<N>where
    N: Model,{ }
```

Models of `N` for [`Factory::recycle`](struct.Factory.md#method.recycle "method laravel::model::Factory::recycle"), which may be a model, a reference to one, or a `Vec` or slice of them.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoModels%3CN%3E-for-%26N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#764)

### impl\<N\> [IntoModels](trait.IntoModels.md)\<N\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where N: [Model](trait.Model.md),

<a id="impl-IntoModels%3CN%3E-for-%26Vec%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#782)

### impl\<N\> [IntoModels](trait.IntoModels.md)\<N\> for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where N: [Model](trait.Model.md),

<a id="impl-IntoModels%3CN%3E-for-%26%5BN%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#776)

### impl\<N\> [IntoModels](trait.IntoModels.md)\<N\> for &[[N]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where N: [Model](trait.Model.md),

<a id="impl-IntoModels%3CN%3E-for-Vec%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#770)

### impl\<N\> [IntoModels](trait.IntoModels.md)\<N\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where N: [Model](trait.Model.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoModels%3CN%3E-for-N"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#758)

### impl\<N\> [IntoModels](trait.IntoModels.md)\<N\> for N

where N: [Model](trait.Model.md),
