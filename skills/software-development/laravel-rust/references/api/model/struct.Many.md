> Laravel Rust 0.1.4 · `laravel::model::Many` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Many.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#277)

[laravel](../index.md)::[model](index.md)

# Struct Many 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#277)

``` rust
pub struct Many<M>where
    M: Model,{ /* private fields */ }
```

Several rows of a factory, which [`Factory::count`](struct.Factory.md#method.count "method laravel::model::Factory::count") returns.

It has the factory’s generic methods and [`sequence`](#method.sequence "method laravel::model::Many::sequence"), but not the states of the application’s factory. Call those states before `count`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Many%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#282)

### impl\<M\> [Many](struct.Many.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.state"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#284)

#### `pub fn state( self, state: impl Fn(<M as Model>::Create, &mut Faker) -> <M as Model>::Create + Send + Sync + 'static, ) -> Many<M>`

Changes each row’s create, like [`Factory::state`](struct.Factory.md#method.state "method laravel::model::Factory::state").

<a id="method.sequence"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#292)

#### `pub fn sequence( self, sequence: impl Fn(<M as Model>::Create, &mut Faker, usize) -> <M as Model>::Create + Send + Sync + 'static, ) -> Many<M>`

Changes each row’s create by its position, counting from 0, such as to make every other user an admin.

The closure receives the create builder, the [`Faker`](struct.Faker.md "struct laravel::model::Faker"), and the position.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#305)

#### `pub fn has<R, Q, C>(self, relation: R, children: C) -> Many<M>`

where R: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Q: [ChildrenQuery](trait.ChildrenQuery.md)\<M\>, C: [IntoChildren](trait.IntoChildren.md)\<M, Q\>,

Creates `children` with each row, like [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has").

<a id="panics"></a>

##### [§](#panics)Panics

Panics in the same cases as [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has").

<a id="method.for_"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#322)

#### `pub fn for_<R, Q, P>(self, relation: R, parent: P) -> Many<M>`

where R: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Q: ParentQuery\<M, P\>,

Gives each row `parent`, like [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_"). A factory creates one model, which every row belongs to.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics in the same cases as [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_").

<a id="method.recycle"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#332)

#### `pub fn recycle<N>(self, models: impl IntoModels<N>) -> Many<M>`

where N: [Model](trait.Model.md),

Uses `models` for the parents of their type, like [`Factory::recycle`](struct.Factory.md#method.recycle "method laravel::model::Factory::recycle").

<a id="method.after_creating"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#337)

#### `pub fn after_creating<F, Fut>(self, callback: F) -> Many<M>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(M) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Runs `callback` with each model, like [`Factory::after_creating`](struct.Factory.md#method.after_creating "method laravel::model::Factory::after_creating").

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#354)

#### `pub fn create(self) -> CreateMany<M>`

Returns the create of the rows, which runs in one transaction.

Await it to create the rows and get them back in order.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when called outside an application, because the application holds the factory’s fake data.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#375)

#### `pub fn insert(self) -> impl Future<Output = Result<u64, Error>> + Send + 'static`

Inserts the rows without reading them back, and returns the number of inserted rows.

The method uses as few statements as the driver’s limit on parameters allows. Like a model’s `insert`, it sets timestamps and generated keys, and runs no hooks, no events, and no [`after_creating`](#method.after_creating "method laravel::model::Many::after_creating") callbacks. Give it existing parents with `for_` or `recycle`.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when a row would create related models, when the factory has `after_creating` callbacks, when a row lacks a required column, or when a query fails.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when called outside an application, because the application holds the factory’s fake data.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Many%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#417)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Many](struct.Many.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#418)

#### `fn clone(&self) -> Many<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Many%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#426)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Many](struct.Many.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#427)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#871)

### impl\<P, N\> [IntoChildren](trait.IntoChildren.md)\<P, [Builder](../db/struct.Builder.md)\<N\>\> for [Many](struct.Many.md)\<N\>

where P: [Model](trait.Model.md) + \_\_HasMany\<N\>, N: [Model](trait.Model.md),

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#877)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Many](struct.Many.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,
