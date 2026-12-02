> Laravel Rust 0.1.4 · `laravel::model::IntoKeys` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoKeys.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#589)

[laravel](../index.md)::[model](index.md)

# Trait IntoKeys 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#589)

``` rust
pub trait IntoKeys<N, V = Values>where
    N: Model,{ }
```

Related models of `N`, or their keys, which the writes of [`ManyToMany`](struct.ManyToMany.md "struct laravel::model::ManyToMany") accept.

The writes accept a model, a key, a reference to either, or an array, `Vec`, or slice of them. `#[model]` implements this trait for the model, its key, and references to them.

In `attach`, `sync`, and `toggle`, a pair of any of these and values gives their join rows the values. The values have type `V`. For a relation without a join row, they’re [`Values`](../db/struct.Values.md "struct laravel::db::Values") from `db::values!`. For a relation with a join row, they’re the relation’s [`JoinValues`](struct.JoinValues.md "struct laravel::model::JoinValues") from [`joined!`](super::joined). A list of pairs gives each join row its own values:

``` rust
use laravel::db;

post.tags().attach([&laravel, &rust]).await?;
post.tags().attach([1, 2]).await?;
post.tags().detach(laravel.id).await?;
post.tags().sync(&tags).await?;
post.tags().sync((&tags, db::values! { pinned: false })).await?;

post.tags()
    .attach([
        (&rust, db::values! { pinned: true }),
        (&laravel, db::values! { pinned: false }),
    ])
    .await?;
```

Passing a model of another type doesn’t compile:

[ⓘ](trait.IntoKeys.md)

``` rust
post.tags().attach(&other).await?;
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#675)

### impl\<'a, N, V, T, const LEN: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for &'a [[T; LEN]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where N: [Model](trait.Model.md), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [IntoKeys](trait.IntoKeys.md)\<N, V\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#684)

### impl\<'a, N, V, T\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for &'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where N: [Model](trait.Model.md), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [IntoKeys](trait.IntoKeys.md)\<N, V\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#666)

### impl\<'a, N, V, T\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for &'a [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where N: [Model](trait.Model.md), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [IntoKeys](trait.IntoKeys.md)\<N, V\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#707)

### impl\<N, J, T, W\> [IntoKeys](trait.IntoKeys.md)\<N, [JoinValues](struct.JoinValues.md)\<J\>\> for [(T, W)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md), T: [IntoKeys](trait.IntoKeys.md)\<N, [JoinValues](struct.JoinValues.md)\<J\>\>, W: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[JoinValues](struct.JoinValues.md)\<J\>\>,

Related models with the values of their join rows, through a relation with the join row `J`.

The values come from `joined!` or from the builder that the join row’s `values()` starts. When `W` is neither, the compiler error names `IntoKeys` instead of `From`, whose implementations point at the join row’s derive.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#694)

### impl\<N, T\> [IntoKeys](trait.IntoKeys.md)\<N\> for (T, [Values](../db/struct.Values.md))

where N: [Model](trait.Model.md), T: [IntoKeys](trait.IntoKeys.md)\<N\>,

Related models with the values of their join rows, through a relation without a join row.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#654)

### impl\<N, V, T, const LEN: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for [[T; LEN]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where N: [Model](trait.Model.md), T: [IntoKeys](trait.IntoKeys.md)\<N, V\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#660)

### impl\<N, V, T\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where N: [Model](trait.Model.md), T: [IntoKeys](trait.IntoKeys.md)\<N, V\>,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#727)

### impl\<N, J, V\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for &[Joined](struct.Joined.md)\<N, J\>

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#721)

### impl\<N, J, V\> [IntoKeys](trait.IntoKeys.md)\<N, V\> for [Joined](struct.Joined.md)\<N, J\>

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

A related model that a query loaded with its join row.
