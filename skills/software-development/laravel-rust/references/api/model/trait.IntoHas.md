> Laravel Rust 0.1.4 · `laravel::model::IntoHas` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoHas.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#266)

[laravel](../index.md)::[model](index.md)

# Trait IntoHas 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#266)

``` rust
pub trait IntoHas<M>where
    M: Model,{
    type Related;
}
```

The relations that [`Builder::has`](../db/struct.Builder.md#method.has "method laravel::db::Builder::has"), [`Builder::has_where`](../db/struct.Builder.md#method.has_where "method laravel::db::Builder::has_where"), [`Builder::doesnt_have`](../db/struct.Builder.md#method.doesnt_have "method laravel::db::Builder::doesnt_have"), and [`Builder::doesnt_have_where`](../db/struct.Builder.md#method.doesnt_have_where "method laravel::db::Builder::doesnt_have_where") accept.

The relation is a relation method, such as `User::posts`, or a `#[morph_to]` relation narrowed to one model, such as `Comment::commentable.of::<Post>()`.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#268)

#### `type Related`

The model that the relation returns, or the `#[morph]` enum of a `#[morph_to]` relation.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#775)

### impl\<K, N\> [IntoHas](trait.IntoHas.md)\<\<K as MorphField\>::Parent\> for [MorphOf](struct.MorphOf.md)\<K, N\>

where K: MorphField, N: [Model](trait.Model.md), \<K as MorphField\>::Enum: Variant\<N\>,

<a id="associatedtype.Related-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#781)

#### `type Related = N`

<a id="impl-IntoHas%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#284)

### impl\<M, Q, F\> [IntoHas](trait.IntoHas.md)\<M\> for F

where M: [Model](trait.Model.md), Q: \_\_RelationMethod\<M\>, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="associatedtype.Related-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#285)

#### `type Related = <Q as __RelationMethod<M>>::Related`
