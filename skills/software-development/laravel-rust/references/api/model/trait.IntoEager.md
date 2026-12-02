> Laravel Rust 0.1.4 · `laravel::model::IntoEager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoEager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#455)

[laravel](../index.md)::[model](index.md)

# Trait IntoEager 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#455)

``` rust
pub trait IntoEager<M>where
    M: Model,{ }
```

The relations that [`Builder::with`](../db/struct.Builder.md#method.with "method laravel::db::Builder::with") and `load` accept.

The relations are a relation method such as `User::posts`, an [`Eager`](struct.Eager.md "struct laravel::model::Eager") built from one, or a tuple of up to eight of them, such as `(Post::user, Post::comments)`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#571)

### impl\<M, A, B, C, D, E, F, G, H\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>, D: [IntoEager](trait.IntoEager.md)\<M\>, E: [IntoEager](trait.IntoEager.md)\<M\>, F: [IntoEager](trait.IntoEager.md)\<M\>, G: [IntoEager](trait.IntoEager.md)\<M\>, H: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#570)

### impl\<M, A, B, C, D, E, F, G\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>, D: [IntoEager](trait.IntoEager.md)\<M\>, E: [IntoEager](trait.IntoEager.md)\<M\>, F: [IntoEager](trait.IntoEager.md)\<M\>, G: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#569)

### impl\<M, A, B, C, D, E, F\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>, D: [IntoEager](trait.IntoEager.md)\<M\>, E: [IntoEager](trait.IntoEager.md)\<M\>, F: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#568)

### impl\<M, A, B, C, D, E\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>, D: [IntoEager](trait.IntoEager.md)\<M\>, E: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#567)

### impl\<M, A, B, C, D\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>, D: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#566)

### impl\<M, A, B, C\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>, C: [IntoEager](trait.IntoEager.md)\<M\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#565)

### impl\<M, A, B\> [IntoEager](trait.IntoEager.md)\<M\> for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where M: [Model](trait.Model.md), A: [IntoEager](trait.IntoEager.md)\<M\>, B: [IntoEager](trait.IntoEager.md)\<M\>,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoEager%3C%3CK+as+MorphField%3E::Parent%3E-for-MorphEager%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#916)

### impl\<K\> [IntoEager](trait.IntoEager.md)\<\<K as MorphField\>::Parent\> for [MorphEager](struct.MorphEager.md)\<K\>

where K: MorphField,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#512)

### impl\<M, N\> [IntoEager](trait.IntoEager.md)\<M\> for [Eager](struct.Eager.md)\<M, N\>

where M: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="impl-IntoEager%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#536)

### impl\<M, Q, F\> [IntoEager](trait.IntoEager.md)\<M\> for F

where M: [Model](trait.Model.md), Q: \_\_RelationMethod\<M\>, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,
