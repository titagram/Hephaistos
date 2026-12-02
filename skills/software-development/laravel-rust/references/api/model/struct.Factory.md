> Laravel Rust 0.1.4 · `laravel::model::Factory` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Factory.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#70)

[laravel](../index.md)::[model](index.md)

# Struct Factory 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#70)

``` rust
pub struct Factory<M>where
    M: Model,{ /* private fields */ }
```

The rows of model `M` that a factory makes, before any of them are created.

`#[factory]` wraps this type in the application’s factory, such as `UserFactory`, which adds the factory’s own states. The [`factory`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::factory) attribute describes how to define one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Factory%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#77)

### impl\<M\> [Factory](struct.Factory.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.state"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#91)

#### `pub fn state( self, state: impl Fn(<M as Model>::Create, &mut Faker) -> <M as Model>::Create + Send + Sync + 'static, ) -> Factory<M>`

Changes each row’s create after the definition and the earlier states.

The closure receives the create builder and the [`Faker`](struct.Faker.md "struct laravel::model::Faker").

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#113)

#### `pub fn has<R, Q, C>(self, relation: R, children: C) -> Factory<M>`

where R: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Q: [ChildrenQuery](trait.ChildrenQuery.md)\<M\>, C: [IntoChildren](trait.IntoChildren.md)\<M, Q\>,

Creates `children` with each row through `relation`.

The `children` are a factory, or `count` of a factory through a `#[has_many]` or `#[belongs_to_many]` relation. Through a `#[belongs_to_many]` relation, `children` may also be existing models, or a pair of either and the values of their join rows, such as `(&tags, db::values! { pinned: true })`.

When the child’s model declares a `#[belongs_to]` relation back to the new row, each created child holds the row in that relation before the child’s [`after_creating`](#method.after_creating "method laravel::model::Factory::after_creating") callbacks run.

<a id="panics"></a>

##### [§](#panics)Panics

The compiler usually rejects a relation and children that don’t fit. When the model has relations of several kinds to the same model, the check happens at runtime instead, and this method panics when `relation` is a `#[belongs_to]` relation, or when it’s a `#[has_one]` relation and `children` is `count` of a factory.

<a id="method.for_"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#135)

#### `pub fn for_<R, Q, P>(self, relation: R, parent: P) -> Factory<M>`

where R: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Q: ParentQuery\<M, P\>,

Gives each row `parent` through `relation`.

The relation is a `#[belongs_to]` relation, or a `#[morph_to]` relation with a model of any type that its `#[morph]` enum lists. The parent is a model, a reference to one, or a factory, which creates one model for all the rows of a `create`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

The compiler usually rejects a relation that isn’t `#[belongs_to]` or `#[morph_to]`. When the model also has a `#[belongs_to]` relation to the same model, the check happens at runtime instead, and this method panics.

<a id="method.recycle"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#148)

#### `pub fn recycle<N>(self, models: impl IntoModels<N>) -> Factory<M>`

where N: [Model](trait.Model.md),

Uses `models` for each parent of their type that a definition or `for_` would otherwise create from a factory.

The models apply to this factory and to the factories it runs. When `models` is a list, each parent gets one of its models at random.

<a id="method.after_creating"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#173)

#### `pub fn after_creating<F, Fut>(self, callback: F) -> Factory<M>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(M) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Runs `callback` with each model the factory creates.

The callback runs inside the create’s transaction, once the model holds the related models that the factory wrote. An error from the callback rolls back the create.

``` rust
impl UserFactory {
    pub fn announced(self) -> Self {
        self.after_creating(|user| async move {
            tracing::info!(user = user.id, "Created a user");

            Ok(())
        })
    }
}
```

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#183)

#### `pub fn count(self, count: usize) -> Many<M>`

Returns `count` rows of the factory, which are created together.

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#196)

#### `pub fn create(self) -> <M as Model>::Create`

Returns the create of one row, built from the definition and the factory’s states.

Await it to create the row, or call a setter first to change a column.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when called outside an application, because the application holds the factory’s fake data.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Factory%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#244)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Factory](struct.Factory.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#245)

#### `fn clone(&self) -> Factory<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Factory%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#255)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Factory](struct.Factory.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#256)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-ForMorph%3CE%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#658)

### impl\<E, N\> [ForMorph](trait.ForMorph.md)\<E\> for [Factory](struct.Factory.md)\<N\>

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),

<a id="impl-ForParent%3CN%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#566)

### impl\<N\> [ForParent](trait.ForParent.md)\<N\> for [Factory](struct.Factory.md)\<N\>

where N: [Model](trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#859)

### impl\<P, N\> [IntoChildren](trait.IntoChildren.md)\<P, [Builder](../db/struct.Builder.md)\<N\>\> for [Factory](struct.Factory.md)\<N\>

where P: [Model](trait.Model.md) + \_\_Has\<N\>, N: [Model](trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#865)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Factory](struct.Factory.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="impl-IntoMorphParent%3CE%3E-for-Factory%3CN%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1052)

### impl\<E, N\> [IntoMorphParent](trait.IntoMorphParent.md)\<E\> for [Factory](struct.Factory.md)\<N\>

where E: [Morph](trait.Morph.md) + Variant\<N\>, N: [Model](trait.Model.md),

<a id="impl-IntoParent%3CM%3E-for-Factory%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#266)

### impl\<M\> [IntoParent](trait.IntoParent.md)\<M\> for [Factory](struct.Factory.md)\<M\>

where M: [Model](trait.Model.md),
