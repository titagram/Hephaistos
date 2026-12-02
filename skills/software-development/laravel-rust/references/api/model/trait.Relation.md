> Laravel Rust 0.1.4 · `laravel::model::Relation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Relation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#121)

[laravel](../index.md)::[model](index.md)

# Trait Relation 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#121)

``` rust
pub trait Relation<M>:
    Copy
    + Send
    + Sync
    + 'staticwhere
    M: Model,{
    type Related: Model;

    // Provided methods
    fn with(
        self,
        relations: impl IntoEager<Self::Related>,
    ) -> Eager<M, Self::Related> { ... }
    fn query(
        self,
        clauses: impl FnOnce(Builder<Self::Related>) -> Builder<Self::Related>,
    ) -> Eager<M, Self::Related> { ... }
    fn exists(self) -> Condition { ... }
    fn exists_where(self, condition: impl IntoCondition) -> Condition { ... }
    fn count(self) -> RelationCount { ... }
    fn count_where(self, condition: impl IntoCondition) -> RelationCount { ... }
}
```

A relation method used as a value, such as `User::posts`, which names the relation in `with`, `has`, and `with_count`.

`#[model]` generates a method for each relation field, and that method is the relation. A relation method of `User` takes `&User`, so a `User` query only accepts relations of `User`:

``` rust
use laravel::model::{HasMany, Relation, model};

#[model]
pub struct User {
    pub id: i64,
    #[has_many]
    pub posts: HasMany<Post>,
}

#[model]
pub struct Post {
    pub id: i64,
    pub user_id: i64,
    pub votes: i64,
    #[has_many]
    pub comments: HasMany<Comment>,
}

#[model]
pub struct Comment {
    pub id: i64,
    pub post_id: i64,
}

let users = User::query()
    .filter(User::posts.exists() | User::id.eq(1))
    .with(User::posts.with(Post::comments))
    .with(User::posts.query(|posts| posts.filter(Post::votes.gt(10)).limit(3)))
    .get()
    .await?;
```

Passing a relation of another model doesn’t compile:

[ⓘ](trait.Relation.md)

``` rust
let query = User::query().with(Post::comments);
```

[ⓘ](trait.Relation.md)

``` rust
let query = User::query().has(Post::comments);
```

[ⓘ](trait.Relation.md)

``` rust
let query = User::query().with((User::posts, Post::comments));
```

A nested relation must belong to the related model:

[ⓘ](trait.Relation.md)

``` rust
let query = User::query().with(User::posts.with(User::posts));
```

Calling the trait’s methods requires the trait in scope, which `laravel::prelude` provides.

Every function from `&M` to a model query implements the trait, so the compiler checks the parent and related models. A function that `#[model]` didn’t generate for a relation field panics when a query uses it.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#123)

#### `type Related: Model`

The model the relation returns.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#134)

#### `fn with( self, relations: impl IntoEager<Self::Related>, ) -> Eager<M, Self::Related>`

Loads this relation, and loads `relations` into each related model.

The `relations` are one relation or a tuple of them, such as `Post::comments.with((Comment::author, Comment::likes))`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `self`, or one of `relations`, isn’t a relation method that `#[model]` generated.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#149)

#### `fn query( self, clauses: impl FnOnce(Builder<Self::Related>) -> Builder<Self::Related>, ) -> Eager<M, Self::Related>`

Loads this relation with clauses for the related query, such as filters, an ordering, and a limit.

A limit and an offset apply to each parent’s models separately, in the query’s order or by key when the query has no order. They use the `row_number()` window function, which needs SQLite 3.25, MySQL 8.0, or MariaDB 10.2 or later.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when `self` isn’t a relation method that `#[model]` generated.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#162)

#### `fn exists(self) -> Condition`

Returns the condition that a model has at least one related row, as a correlated `exists` subquery.

Combine the condition with `|`, or nest it in [`Builder::has_where`](../db/struct.Builder.md#method.has_where "method laravel::db::Builder::has_where").

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when `self` isn’t a relation method that `#[model]` generated.

<a id="method.exists_where"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#175)

#### `fn exists_where(self, condition: impl IntoCondition) -> Condition`

Returns the condition that a model has at least one related row that meets `condition`, such as `User::posts.exists_where(Post::votes.gt(10))`.

[`Builder::has_where`](../db/struct.Builder.md#method.has_where "method laravel::db::Builder::has_where") adds the same condition to a query.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when `self` isn’t a relation method that `#[model]` generated.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#189)

#### `fn count(self) -> RelationCount`

Returns the number of a model’s related rows, as a correlated subquery.

Compare the count with a number, such as `User::posts.count().ge(3)`, or order by it. The comparison is a condition, so it combines with `|` and nests in [`Builder::has_where`](../db/struct.Builder.md#method.has_where "method laravel::db::Builder::has_where").

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when `self` isn’t a relation method that `#[model]` generated.

<a id="method.count_where"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#200)

#### `fn count_where(self, condition: impl IntoCondition) -> RelationCount`

Returns the number of a model’s related rows that meet `condition`, like [`count`](#method.count "method laravel::model::Relation::count"), such as `User::posts.count_where(Post::votes.gt(10)).ge(3)`.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when `self` isn’t a relation method that `#[model]` generated.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Relation%3CM%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#293)

### impl\<M, Q, F\> [Relation](trait.Relation.md)\<M\> for F

where M: [Model](trait.Model.md), Q: [RelationQuery](trait.RelationQuery.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;M](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> Q + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="associatedtype.Related-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#294)

#### `type Related = <Q as RelationQuery>::Related`
