> Laravel Rust 0.1.4 · `laravel::model::IntoCount` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoCount.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#471)

[laravel](../index.md)::[model](index.md)

# Trait IntoCount 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#471)

``` rust
pub trait IntoCount<M>where
    M: Model,{ }
```

The relations that [`Builder::with_count`](../db/struct.Builder.md#method.with_count "method laravel::db::Builder::with_count") counts and [`Builder::with_exists`](../db/struct.Builder.md#method.with_exists "method laravel::db::Builder::with_exists") checks.

The relations are a relation method such as `User::posts`, an [`Eager`](struct.Eager.md "struct laravel::model::Eager") built from one, or a tuple of up to eight of them. A `#[morph_to]` relation refers to one row, so it has nothing to count.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#571)

### impl\<M, A, B, C, D, E, F, G, H\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>, D: [IntoCount](trait.IntoCount.md)\<M\>, E: [IntoCount](trait.IntoCount.md)\<M\>, F: [IntoCount](trait.IntoCount.md)\<M\>, G: [IntoCount](trait.IntoCount.md)\<M\>, H: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#570)

### impl\<M, A, B, C, D, E, F, G\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>, D: [IntoCount](trait.IntoCount.md)\<M\>, E: [IntoCount](trait.IntoCount.md)\<M\>, F: [IntoCount](trait.IntoCount.md)\<M\>, G: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#569)

### impl\<M, A, B, C, D, E, F\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>, D: [IntoCount](trait.IntoCount.md)\<M\>, E: [IntoCount](trait.IntoCount.md)\<M\>, F: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#568)

### impl\<M, A, B, C, D, E\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>, D: [IntoCount](trait.IntoCount.md)\<M\>, E: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#567)

### impl\<M, A, B, C, D\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>, D: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#566)

### impl\<M, A, B, C\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>, C: [IntoCount](trait.IntoCount.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#565)

### impl\<M, A, B\> [IntoCount](trait.IntoCount.md)\<M\> for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoCount](trait.IntoCount.md)\<M\>, B: [IntoCount](trait.IntoCount.md)\<M\>,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#519)

### impl\<M, N\> [IntoCount](trait.IntoCount.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="impl-IntoCount%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#529)

### impl\<M, Q, F\> [IntoCount](trait.IntoCount.md)\<M\> for F

where M: [Model](trait.Model.md), Q: \_\_Counts, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,
