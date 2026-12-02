> Laravel Rust 0.1.4 · `laravel::model::IntoChildren` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoChildren.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#854)

[laravel](../index.md)::[model](index.md)

# Trait IntoChildren 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#854)

``` rust
pub trait IntoChildren<P, Q>where
    P: Model,
    Q: RelationQuery,{ }
```

The related models that [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has") accepts through a relation of `P` whose method returns `Q`.

Every relation accepts a factory, and a `#[has_many]` relation also accepts `count` of one. A `#[belongs_to_many]` relation also accepts existing models, alone or in an array, `Vec`, or slice, by value or by reference. It also accepts a pair of any of these and the values of their join rows.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#939)

### impl\<P, N, C\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N\>\> for (C, [Values](../db/struct.Values.md))

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N\>\>,

Related models with the same values for each of their join rows, through a relation without a join row.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#968)

### impl\<P, N, J, C, F\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [(C, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>, C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\>, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)) -\> \<J as JoinItem\<N\>\>::Values + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Related models with the values of each join row by the related model’s position.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#953)

### impl\<P, N, J, C\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for (C, [JoinValues](struct.JoinValues.md)\<J\>)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md), C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\>,

Related models with the same values for each of their join rows, through a relation with the join row `J`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#931)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[[N; COUNT]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#925)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for \[[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html); [COUNT](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#919)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [[N; COUNT]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#883)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#895)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#913)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &\[[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\]

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#889)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[[N]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#907)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#901)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#865)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Factory](struct.Factory.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#877)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Many](struct.Many.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#859)

### impl\<P, N\> [IntoChildren](trait.IntoChildren.md)\<P, [Builder](../db/struct.Builder.md)\<N\>\> for [Factory](struct.Factory.md)\<N\>

where P: [Model](trait.Model.md) + \_\_Has\<N\>, N: [Model](trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#871)

### impl\<P, N\> [IntoChildren](trait.IntoChildren.md)\<P, [Builder](../db/struct.Builder.md)\<N\>\> for [Many](struct.Many.md)\<N\>

where P: [Model](trait.Model.md) + \_\_HasMany\<N\>, N: [Model](trait.Model.md),
