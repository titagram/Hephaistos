> Laravel Rust 0.1.4 · `laravel::model` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/mod.rs#1)

[laravel](../index.md)

# Module model 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/mod.rs#1)

Models, which are structs whose values are rows of a table, with typed columns and queries.

Most of an application’s work is reading and writing rows, such as users and their posts. [`#[model]`](attr.model.md "attr laravel::model::model") makes a struct the model of a table. The struct gets a typed [`Column`](struct.Column.md "struct laravel::model::Column") constant for each field and queries that return the struct. It also gets creates and updates whose values the compiler checks against the columns’ types, and relations that load related models.

``` rust
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
pub struct User {
    pub id: i64,
    pub name: String,
    pub email: String,
    pub votes: i64,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

let popular: Vec<User> = User::query()
    .filter(User::votes.gt(100) & User::email.ends_with("@laravel.com"))
    .order_by(User::name)
    .get()
    .await?;
```

To learn how to declare, query, and write models, check out the [models guide](../../manual/models.md). To learn about relations, check out the [relationships guide](../../manual/model-relationships.md).

<a id="macros"></a>

## Macros

[create](macro.create.md)  
Creates models with struct syntax.

[row](macro.row.md)  
Writes a row of a model for its `insert` and `upsert`.

[update](macro.update.md)  
Updates a model, or the rows of a model query, with struct syntax.

<a id="structs"></a>

## Structs

[BelongsTo](struct.BelongsTo.md)  
A model that this model refers to with a foreign key, such as a post’s author.

[BelongsToMany](struct.BelongsToMany.md)  
The models that this model is linked to through a join table, such as a post’s tags.

[Change](struct.Change.md)  
One column of [`Changes`](struct.Changes.md "struct laravel::model::Changes"), with its values as the database stores them.

[Changes](struct.Changes.md)  
The columns that an update of model `M` changes, with the model before and after the update.

[Column](struct.Column.md)  
A column of model `M` whose values have type `T`, such as `User::email`.

[CreateMany](struct.CreateMany.md)  
Several creates of model `M` that run in one transaction and return the models in order.

[Created](struct.Created.md)  
The event that a create dispatches after inserting a model.

[Deleted](struct.Deleted.md)  
The event that `delete` and `destroy` dispatch after deleting a model’s row.

[Draft](struct.Draft.md)  
The columns that a create is about to insert into a row of model `M`, which [`Hooks::creating`](trait.Hooks.md#method.creating "associated function laravel::model::Hooks::creating") reads and changes.

[Eager](struct.Eager.md)  
A relation to load into the models of a query, with the clauses of its own query.

[Factory](struct.Factory.md)  
The rows of model `M` that a factory makes, before any of them are created.

[Faker](struct.Faker.md)  
A generator of random fake data for a factory’s definition, states, and sequences.

[Field](struct.Field.md)  
A column of a [`Meta`](struct.Meta.md "struct laravel::model::Meta"), with a function that reads the column’s value from a model.

[FindOrCreate](struct.FindOrCreate.md)  
A pending `first_or_create` or `update_or_create` call on a model.

[HasMany](struct.HasMany.md)  
The models that refer to this model with a foreign key, such as a user’s posts.

[HasManyThrough](struct.HasManyThrough.md)  
The models that this model reaches through intermediate models, such as a project’s deployments through its environments.

[HasOne](struct.HasOne.md)  
The one model that refers to this model with a foreign key, such as a user’s profile.

[HasOneThrough](struct.HasOneThrough.md)  
The one model that this model reaches through an intermediate model, such as the owner of a mechanic’s car.

[JoinMorphColumns](struct.JoinMorphColumns.md)  
A join row’s [`MorphKey`](struct.MorphKey.md "struct laravel::model::MorphKey") field used as a value, such as `Tagging::taggable`, which `#[morph_to_many]` and `#[morphed_by_many]` name.

[JoinValues](struct.JoinValues.md)  
Values for the columns of a join row `J`, for the writes of a relation whose join row is `J`.

[Joined](struct.Joined.md)  
A related model with the join table row that links it to its parent, as a `BelongsToMany<Role, Membership>` holds them.

[JoinedQuery](struct.JoinedQuery.md)  
One parent’s related models with their join rows, which [`ManyToMany::joined`](struct.ManyToMany.md#method.joined "method laravel::model::ManyToMany::joined") returns.

[Many](struct.Many.md)  
Several rows of a factory, which [`Factory::count`](struct.Factory.md#method.count "method laravel::model::Factory::count") returns.

[ManyToMany](struct.ManyToMany.md)  
The related models of one parent through a `#[belongs_to_many]` relation, such as `post.tags()`.

[Meta](struct.Meta.md)  
What a query needs to know about a [`Model`](trait.Model.md "trait laravel::model::Model").

[ModelNotFound](struct.ModelNotFound.md)  
The error when no row matches a lookup that requires one, such as `User::find_or_fail` or a query’s `first_or_fail`.

[MorphEager](struct.MorphEager.md)  
A `#[morph_to]` relation to load, with clauses and relations for the queries of its variants.

[MorphKey](struct.MorphKey.md)  
The type and key of the model that a join table’s row links, such as a `taggables` row’s `taggable_type` and `taggable_id`.

[MorphMany](struct.MorphMany.md)  
The models whose `#[morph_to]` relation refers to this model, such as a post’s comments.

[MorphOf](struct.MorphOf.md)  
A `#[morph_to]` relation narrowed to an `N`, such as `Comment::commentable.of::<Post>()`.

[MorphOne](struct.MorphOne.md)  
The one model whose `#[morph_to]` relation refers to this model, such as a post’s image.

[MorphQuery](struct.MorphQuery.md)  
The query that a `#[morph_to]` relation method returns, such as `comment.commentable()`.

[MorphTo](struct.MorphTo.md)  
A model that a `#[morph_to]` relation refers to, such as the post or video that a comment belongs to.

[MorphToMany](struct.MorphToMany.md)  
The models that this model is linked to through a join table whose rows hold this model’s morph name, such as a post’s tags in a `taggables` table that links tags to both posts and videos.

[MorphType](struct.MorphType.md)  
The value of a polymorphic relation’s type column, such as `commentable_type`.

[MorphedByMany](struct.MorphedByMany.md)  
The models of one type that are linked to this model through a join table whose rows hold their morph name, such as a tag’s posts.

[RelationCount](struct.RelationCount.md)  
The number of a model’s related rows, such as `User::posts.count()`, which a query computes for each row it reads.

[Replica](struct.Replica.md)  
The columns of a model to copy into a new row, which the model’s `replicate` returns.

[Stamp](struct.Stamp.md)  
A timestamp column of a [`Meta`](struct.Meta.md "struct laravel::model::Meta"), with a function that sets the column’s value on a model.

[SyncChanges](struct.SyncChanges.md)  
The related keys that [`ManyToMany::sync`](struct.ManyToMany.md#method.sync "method laravel::model::ManyToMany::sync") and [`ManyToMany::toggle`](struct.ManyToMany.md#method.toggle "method laravel::model::ManyToMany::toggle") attached, detached, and updated.

[Unique](struct.Unique.md)  
The generator that [`Faker::unique`](struct.Faker.md#method.unique "method laravel::model::Faker::unique") returns.

[Updated](struct.Updated.md)  
The event that an update dispatches after writing changes.

[Users](struct.Users.md)  
The [`UserProvider`](../auth/trait.UserProvider.md "trait laravel::auth::UserProvider") for a model that derives [`Authenticatable`](../auth/trait.Authenticatable.md "trait laravel::auth::Authenticatable").

<a id="enums"></a>

## Enums

[FoundOrCreated](enum.FoundOrCreated.md)  
The model that a [`FindOrCreate`](struct.FindOrCreate.md "struct laravel::model::FindOrCreate") returns, with whether its row already existed or the call inserted it.

[KeySource](enum.KeySource.md)  
Where `create` gets a new row’s key.

<a id="traits"></a>

## Traits

[ChildrenQuery](trait.ChildrenQuery.md)  
A query that a relation of `P` returns, through which [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has") writes related models.

[Columns](trait.Columns.md)  
Columns of model `M`, which a model’s `upsert` accepts for `unique_by` and `updates`.

[ComparableList](trait.ComparableList.md)  
What a column’s [`is_in`](struct.Column.md#method.is_in "method laravel::model::Column::is_in") accepts: a list of values that the column can be [compared with](trait.ComparableTo.md "trait laravel::model::ComparableTo"), or a `db::table` query that selects one column.

[ComparableTo](trait.ComparableTo.md)  
A value that a column of type `T` can be compared with.

[FakeInteger](trait.FakeInteger.md)  
An integer type that [`Faker::number`](struct.Faker.md#method.number "method laravel::model::Faker::number") returns.

[Fill](trait.Fill.md)  
A struct whose fields hold column values for model `M`, which the `fill` method of a create or an update sets.

[FillValue](trait.FillValue.md)  
A value for a column of type `T`, which a create’s setters and [`Fill`](trait.Fill.md "trait laravel::model::Fill") fields accept.

[ForMorph](trait.ForMorph.md)  
A parent that [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_") gives every row through a `#[morph_to]` relation.

[ForParent](trait.ForParent.md)  
A parent that [`Factory::for_`](struct.Factory.md#method.for_ "method laravel::model::Factory::for_") gives every row.

[ForeignKey](trait.ForeignKey.md)  
A foreign key field’s value, read as the key it refers to.

[Hooks](trait.Hooks.md)  
Code that runs before a model’s writes.

[IntoAggregate](trait.IntoAggregate.md)  
The relation whose rows [`Builder::with_sum`](../db/struct.Builder.md#method.with_sum "method laravel::db::Builder::with_sum"), [`Builder::with_max`](../db/struct.Builder.md#method.with_max "method laravel::db::Builder::with_max"), [`Builder::with_min`](../db/struct.Builder.md#method.with_min "method laravel::db::Builder::with_min"), and [`Builder::with_avg`](../db/struct.Builder.md#method.with_avg "method laravel::db::Builder::with_avg") compute over.

[IntoChildren](trait.IntoChildren.md)  
The related models that [`Factory::has`](struct.Factory.md#method.has "method laravel::model::Factory::has") accepts through a relation of `P` whose method returns `Q`.

[IntoCount](trait.IntoCount.md)  
The relations that [`Builder::with_count`](../db/struct.Builder.md#method.with_count "method laravel::db::Builder::with_count") counts and [`Builder::with_exists`](../db/struct.Builder.md#method.with_exists "method laravel::db::Builder::with_exists") checks.

[IntoCreate](trait.IntoCreate.md)  
A value that a create of model `M` accepts.

[IntoEager](trait.IntoEager.md)  
The relations that [`Builder::with`](../db/struct.Builder.md#method.with "method laravel::db::Builder::with") and `load` accept.

[IntoHas](trait.IntoHas.md)  
The relations that [`Builder::has`](../db/struct.Builder.md#method.has "method laravel::db::Builder::has"), [`Builder::has_where`](../db/struct.Builder.md#method.has_where "method laravel::db::Builder::has_where"), [`Builder::doesnt_have`](../db/struct.Builder.md#method.doesnt_have "method laravel::db::Builder::doesnt_have"), and [`Builder::doesnt_have_where`](../db/struct.Builder.md#method.doesnt_have_where "method laravel::db::Builder::doesnt_have_where") accept.

[IntoJoinValue](trait.IntoJoinValue.md)  
A value for a join row’s column of type `T`, which `joined!` accepts.

[IntoKeys](trait.IntoKeys.md)  
Related models of `N`, or their keys, which the writes of [`ManyToMany`](struct.ManyToMany.md "struct laravel::model::ManyToMany") accept.

[IntoModels](trait.IntoModels.md)  
Models of `N` for [`Factory::recycle`](struct.Factory.md#method.recycle "method laravel::model::Factory::recycle"), which may be a model, a reference to one, or a `Vec` or slice of them.

[IntoMorph](trait.IntoMorph.md)  
A model that a `#[morph_to]` relation’s setter accepts, such as `&post` in `create!(Comment { commentable: &post, .. })`.

[IntoMorphParent](trait.IntoMorphParent.md)  
A value that a create builder’s `#[morph_to]` setter accepts.

[IntoParent](trait.IntoParent.md)  
A value that a create builder’s `#[belongs_to]` setter accepts.

[IntoRow](trait.IntoRow.md)  
A row of model `M` for [`insert`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::model) and [`upsert`](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro@super::model).

[JoinRow](trait.JoinRow.md)  
The columns of a join table that a `#[belongs_to_many]` relation reads with its related models, such as when a user’s role expires.

[Model](trait.Model.md)  
A struct whose values are rows of a table.

[ModelKey](trait.ModelKey.md)  
A type that can be a model’s key.

[ModelList](trait.ModelList.md)  
Methods on a list of models, such as the `Vec` that a query returns, which read the models’ keys and load relations into them.

[Morph](trait.Morph.md)  
An enum of the models that a `#[morph_to]` relation may hold, such as the posts and videos that a comment belongs to.

[MorphRelation](trait.MorphRelation.md)  
The methods of a `#[morph_to]` relation method used as a value, such as `Comment::commentable`.

[Numeric](trait.Numeric.md)  
A column type that `with_sum` adds up and `with_avg` averages.

[Ordered](trait.Ordered.md)  
A column type that `with_max` and `with_min` pick a value from.

[Relation](trait.Relation.md)  
A relation method used as a value, such as `User::posts`, which names the relation in `with`, `has`, and `with_count`.

[RelationQuery](trait.RelationQuery.md)  
The query that a relation method returns, which is a model query, or a [`ManyToMany`](struct.ManyToMany.md "struct laravel::model::ManyToMany") for a `#[belongs_to_many]` relation.

[UpdateValue](trait.UpdateValue.md)  
A value for a column of type `T`, which an update’s setters accept.

<a id="functions"></a>

## Functions

[without_events](fn.without_events.md)  
Runs `future` without dispatching model events, such as to seed rows without sending email.

<a id="attributes"></a>

## Attribute Macros

[factory](attr.factory.md)  
Makes a unit struct the factory of a model, which builds the model’s default row for tests and seeders.

[join_row](attr.join_row.md)  
Makes a struct of a join table’s columns a [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow").

[model](attr.model.md)  
Makes a struct a model, whose values are rows of a table, with a typed column for each field.

[morph](attr.morph.md)  
Declares the models that a `#[morph_to]` relation may hold, as an enum with one variant for each model, such as the posts and videos that a comment belongs to.

<a id="derives"></a>

## Derive Macros

[Fill](derive.Fill.md)  
Derives [`Fill`](trait.Fill.md "trait laravel::model::Fill"), which fills a model’s columns from a struct’s fields of the same names.
