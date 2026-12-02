> Laravel Rust 0.1.4 · `laravel::model::ModelList` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ModelList.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#924)

[laravel](../index.md)::[model](index.md)

# Trait ModelList 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#924)

``` rust
pub trait ModelList<M>where
    M: Model,{
    // Required methods
    fn keys(&self) -> Vec<<M as Model>::Key>;
    fn load(
        &mut self,
        relations: impl IntoEager<M>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>;
    fn load_missing(
        &mut self,
        relations: impl IntoEager<M>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>;
    fn load_count(
        &mut self,
        relations: impl IntoCount<M>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>;
    fn load_exists(
        &mut self,
        relations: impl IntoCount<M>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>;
    fn load_sum<R, C, T>(
        &mut self,
        relation: R,
        column: Column<C, T>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>
       where R: IntoAggregate<M>,
             C: QueryTable<<R as IntoAggregate<M>>::Related>,
             T: Numeric;
    fn load_max<R, C, T>(
        &mut self,
        relation: R,
        column: Column<C, T>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>
       where R: IntoAggregate<M>,
             C: QueryTable<<R as IntoAggregate<M>>::Related>,
             T: Ordered;
    fn load_min<R, C, T>(
        &mut self,
        relation: R,
        column: Column<C, T>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>
       where R: IntoAggregate<M>,
             C: QueryTable<<R as IntoAggregate<M>>::Related>,
             T: Ordered;
    fn load_avg<R, C, T>(
        &mut self,
        relation: R,
        column: Column<C, T>,
    ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>
       where R: IntoAggregate<M>,
             C: QueryTable<<R as IntoAggregate<M>>::Related>,
             T: Numeric;
}
```

Methods on a list of models, such as the `Vec` that a query returns, which read the models’ keys and load relations into them.

``` rust
use laravel::model::ModelList;

let mut users = User::all().await?;
users.load((User::posts, User::roles)).await?;
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.keys"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#939)

#### `fn keys(&self) -> Vec<<M as Model>::Key>`

Returns the key of each model in the list’s order, whatever the key column’s name.

``` rust
use laravel::model::ModelList;

let banned = User::query().filter(User::banned.eq(true)).get().await?;

let posts = Post::query().filter(Post::user_id.is_in(banned.keys())).get().await?;
```

<a id="tymethod.load"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#950)

#### `fn load( &mut self, relations: impl IntoEager<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

Loads `relations`, one relation or a tuple of them, into every model.

Each level of each relation runs one query.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when a query fails or a row can’t be read into the model. It also returns an error when a relation that isn’t an `Option` finds no row, such as a `BelongsTo<User>` whose user was deleted.

<a id="tymethod.load_missing"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#978)

#### `fn load_missing( &mut self, relations: impl IntoEager<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

Loads `relations` into the models that don’t hold them yet, like `load`, and leaves the models that already hold them unchanged.

A model that holds only a count from `with_count` doesn’t count as holding its relation. A nested relation loads the same way into every related model, including related models that were already loaded. The clauses of [`Relation::query`](trait.Relation.md#method.query "method laravel::model::Relation::query") apply only to the models that the method loads into. A level where every model already holds the relation runs no query.

``` rust
use laravel::model::ModelList;

let mut users = User::query().with(User::posts).limit(10).get().await?;
users.extend(User::query().filter(User::id.gt(100)).get().await?);

users.load_missing(User::posts.with(Post::comments)).await?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the same errors as `load`.

<a id="tymethod.load_count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#999)

#### `fn load_count( &mut self, relations: impl IntoCount<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

Counts the related rows of `relations` for every model, like [`Builder::with_count`](../db/struct.Builder.md#method.with_count "method laravel::db::Builder::with_count"), with one query for each relation.

``` rust
use laravel::model::ModelList;

let mut posts = Post::all().await?;
posts.load_count(Post::comments).await?;
posts.load_sum(Post::comments, Comment::likes).await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="tymethod.load_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1007)

#### `fn load_exists( &mut self, relations: impl IntoCount<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

Checks whether every model has related rows of `relations`, like [`Builder::with_exists`](../db/struct.Builder.md#method.with_exists "method laravel::db::Builder::with_exists").

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="tymethod.load_sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1014)

#### `fn load_sum<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](trait.Numeric.md),

Adds up `column` over every model’s related rows, like [`Builder::with_sum`](../db/struct.Builder.md#method.with_sum "method laravel::db::Builder::with_sum").

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="tymethod.load_max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1026)

#### `fn load_max<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](trait.Ordered.md),

Picks the largest value of `column` among every model’s related rows, like [`Builder::with_max`](../db/struct.Builder.md#method.with_max "method laravel::db::Builder::with_max").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="tymethod.load_min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1038)

#### `fn load_min<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](trait.Ordered.md),

Picks the smallest value of `column` among every model’s related rows, like [`Builder::with_min`](../db/struct.Builder.md#method.with_min "method laravel::db::Builder::with_min").

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="tymethod.load_avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1049)

#### `fn load_avg<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](trait.Numeric.md),

Averages `column` over every model’s related rows, like [`Builder::with_avg`](../db/struct.Builder.md#method.with_avg "method laravel::db::Builder::with_avg").

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error when the query fails or a value can’t be decoded.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ModelList%3CM%3E-for-%5BM%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1064)

### impl\<M\> [ModelList](trait.ModelList.md)\<M\> for [[M]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where M: [Model](trait.Model.md),

<a id="method.keys"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1065)

#### `fn keys(&self) -> Vec<<M as Model>::Key>`

<a id="method.load"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1070)

#### `fn load( &mut self, relations: impl IntoEager<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

<a id="method.load_missing"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1075)

#### `fn load_missing( &mut self, relations: impl IntoEager<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

<a id="method.load_count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1089)

#### `fn load_count( &mut self, relations: impl IntoCount<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

<a id="method.load_exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1094)

#### `fn load_exists( &mut self, relations: impl IntoCount<M>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

<a id="method.load_sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1099)

#### `fn load_sum<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](trait.Numeric.md),

<a id="method.load_max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1109)

#### `fn load_max<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](trait.Ordered.md),

<a id="method.load_min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1119)

#### `fn load_min<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Ordered](trait.Ordered.md),

<a id="method.load_avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#1129)

#### `fn load_avg<R, C, T>( &mut self, relation: R, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<(), Error>> + Send + '_>>`

where R: [IntoAggregate](trait.IntoAggregate.md)\<M\>, C: QueryTable\<\<R as [IntoAggregate](trait.IntoAggregate.md)\<M\>\>::[Related](trait.IntoAggregate.md#associatedtype.Related)\>, T: [Numeric](trait.Numeric.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
