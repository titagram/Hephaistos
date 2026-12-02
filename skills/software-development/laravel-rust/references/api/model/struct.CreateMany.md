> Laravel Rust 0.1.4 · `laravel::model::CreateMany` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.CreateMany.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#696)

[laravel](../index.md)::[model](index.md)

# Struct CreateMany 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#696)

``` rust
pub struct CreateMany<M>where
    M: Model,{ /* private fields */ }
```

Several creates of model `M` that run in one transaction and return the models in order.

Inside an existing transaction, the creates run in a savepoint. Build one with `create!([..])` or a query’s [`create_many`](../db/struct.Builder.md#method.create_many "method laravel::db::Builder::create_many").

``` rust
use laravel::model::create;

let posts: Vec<Post> = create!([
    user.posts() { title: "Getting started" },
    user.posts() { title: "Deploying to production" },
])
.await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CreateMany%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#701)

### impl\<M\> [CreateMany](struct.CreateMany.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.quietly"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#710)

#### `pub fn quietly(self) -> CreateMany<M>`

Runs the creates without dispatching model events. Hooks still run.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-CreateMany%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#751)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [CreateMany](struct.CreateMany.md)\<M\>

where M: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#752)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-CreateMany%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#722)

### impl\<M\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [CreateMany](struct.CreateMany.md)\<M\>

where M: [Model](trait.Model.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#723)

#### `type Output = Result<Vec<M>, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#724)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<Vec<M>, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#726)

#### `fn into_future(self) -> <CreateMany<M> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
