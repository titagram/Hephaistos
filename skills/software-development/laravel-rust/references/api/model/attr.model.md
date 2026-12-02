> Laravel Rust 0.1.4 · `laravel::model::model` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/attr.model.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#34)

[laravel](../index.md)::[model](index.md)

# Attribute Macro model 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#34)

``` rust
#[model]
```

Makes a struct a model, whose values are rows of a table, with a typed column for each field.

``` rust
use laravel::model::model;
use laravel::time::Timestamp;
use uuid::Uuid;

#[model(table = "people", connection = "reporting", route_key = "slug")]
pub struct Person {
    #[key]
    pub uuid: Uuid,
    pub slug: String,
    #[column("is_admin")]
    pub admin: bool,
    #[default]
    pub votes: i64,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

| Option or attribute                                                  | Meaning                                                                                                                                                                                                                                                                                                                                                                     |
|----------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `table = ".."`                                                       | The table. By default, the plural of the struct’s name in snake case, so `BlogPost` is `blog_posts`                                                                                                                                                                                                                                                                         |
| `connection = ".."`                                                  | The connection queries run on, instead of the default connection                                                                                                                                                                                                                                                                                                            |
| `route_key = ".."`                                                   | The field that route model binding finds the model by, instead of the key. A route’s `{post:slug}` names another for that route                                                                                                                                                                                                                                             |
| `hooks`                                                              | You implement [`Hooks`](trait.Hooks.md "trait laravel::model::Hooks") for the model. Without it, the macro implements the defaults                                                                                                                                                                                                                                          |
| `#[key]`                                                             | The key field, instead of `id`                                                                                                                                                                                                                                                                                                                                              |
| `#[column("..")]`                                                    | The field’s column, instead of the field’s name                                                                                                                                                                                                                                                                                                                             |
| `#[default]`                                                         | The database supplies the column’s value when an insert leaves it out                                                                                                                                                                                                                                                                                                       |
| `#[embed]`                                                           | A [`db::Embed`](../db/trait.Embed.md "trait laravel::db::Embed") field, a column per field of its struct, named after the field, as `total_amount` for `total`. Takes `prefix = ".."`                                                                                                                                                                                       |
| `#[belongs_to]`                                                      | A [`BelongsTo`](struct.BelongsTo.md "struct laravel::model::BelongsTo") field. Takes `foreign_key` and `owner_key`                                                                                                                                                                                                                                                          |
| `#[has_one]`, `#[has_many]`                                          | A [`HasOne`](struct.HasOne.md "struct laravel::model::HasOne") or [`HasMany`](struct.HasMany.md "struct laravel::model::HasMany") field. Takes `foreign_key` and `local_key`. `#[has_one]` also takes one of `latest_of_many`, `oldest_of_many`, and `of_many`                                                                                                              |
| `#[belongs_to_many]`                                                 | A [`BelongsToMany`](struct.BelongsToMany.md "struct laravel::model::BelongsToMany") field. Takes `table`, `foreign_join_key`, and `related_join_key`                                                                                                                                                                                                                        |
| `#[has_one_through(A::first, B::second)]`, `#[has_many_through(..)]` | A [`HasOneThrough`](struct.HasOneThrough.md "struct laravel::model::HasOneThrough") or [`HasManyThrough`](struct.HasManyThrough.md "struct laravel::model::HasManyThrough") field, which reaches its rows through the model’s relation `first` and the intermediate model’s relation `second`. `#[has_one_through]` takes `latest_of_many`, `oldest_of_many`, and `of_many` |

A relation that holds one model may pick one of many related rows. `latest_of_many` and `oldest_of_many` pick the row with the largest or smallest key, or with the largest or smallest value of the column they name, as in `latest_of_many = Order::placed_at`. `of_many(Order::price, max)` names the column and `max` or `min`. Ties go to the larger or smaller key, and rows whose column is NULL are never picked. A condition on such a relation, in `has_where` or an eager load’s `query`, applies to the row it picked.

Every relation attribute except `#[morph_to]` accepts `filter`, a condition that every related row meets, as in `#[has_many(filter = !Post::published_at.is_null())]`. The relation’s query, `with`, `with_count`, `has`, `has_where`, `doesnt_have_where`, nested route bindings, and through relations that name the relation only read the rows that meet the filter, and `latest_of_many` picks among those rows. A `#[belongs_to_many]` filter may name its join row’s columns.

A create through the relation sets the columns that the filter compares with `eq`. A `#[belongs_to_many]` relation’s `attach`, `sync`, and `toggle` set those columns on the join rows they insert. Its `detach`, `sync`, `toggle`, and `update_join_row` only touch the join rows of related models that meet the filter.

``` rust
use laravel::model::{HasMany, create, model};

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,
    #[has_many(filter = Comment::approved.eq(true))]
    pub approved_comments: HasMany<Comment>,
}

#[model]
pub struct Comment {
    pub id: i64,
    pub post_id: i64,
    pub body: String,
    pub approved: bool,
}

let post = Post::query().with(Post::approved_comments).find_or_fail(1).await?;
assert!(post.approved_comments.iter().all(|comment| comment.approved));

let comment = create!(post.approved_comments() { body: "Thanks!" }).await?;
assert!(comment.approved);
```

A relation field isn’t a column. Rows read from the database leave it unloaded, and `update` doesn’t write it. For each relation field, the macro adds a method of the same name. Calling the method starts a query of the related rows, such as `user.posts()`, and the method as a value names the relation, such as `User::posts` in `with`.

A loaded relation serializes under the field’s name, such as `posts`. A `with_count` count serializes under the name with `_count` added, such as `posts_count`. An unloaded relation is left out. When the struct derives `Deserialize`, it reads both keys back, so the model has the same relations loaded and counted.

The macro derives `Clone`, `Debug`, and serde’s `Serialize`, so the struct doesn’t derive them itself. Every column serializes, so mark the columns that must stay on the server with `#[serde(skip)]`. Derive `Deserialize` when you read the model back, such as from a cache.

The macro implements [`Model`](trait.Model.md "trait laravel::model::Model"), [`FromRow`](../db/trait.FromRow.md "trait laravel::db::FromRow"), and [`RouteModel`](../routing/trait.RouteModel.md "trait laravel::routing::RouteModel"), so a handler can take the model as an argument. It also implements [`Hooks`](trait.Hooks.md "trait laravel::model::Hooks") unless the model has `hooks`. It adds a [`Column`](struct.Column.md "struct laravel::model::Column") constant for each field, such as `Person::slug`, and the methods `query`, `all`, `find`, `find_or_fail`, `find_many`, `first_where`, `create`, `destroy`, `first_or_create`, `update_or_create`, `upsert`, `update`, `increment`, `decrement`, `delete`, `delete_quietly`, `fresh`, `refresh`, `is`, `is_not`, `without_relations`, `replicate`, and `load`.

A field can’t use one of those names, or `fill` or `quietly`, which the builders have. Give the field another name, and keep the column’s name with `#[column("..")]`.

`create` returns a create builder, such as `PersonCreate`, and `update` returns an update builder, such as `PersonUpdate`. Each builder has a setter for each column, named after the field, and a setter for each `#[belongs_to]` relation that takes the related model. A create builder also has a setter for each `#[has_one]`, `#[has_many]`, and `#[belongs_to_many]` relation. That setter takes create builders of the related model, which the create runs after it inserts the row. [`create!`](macro.create.md "macro laravel::model::create") and [`update!`](macro.update.md "macro laravel::model::update") build these builders from struct syntax.

`created_at` and `updated_at` fields of type `Timestamp` or `Option<Timestamp>` hold the times that creates and updates set. The times come from [`laravel::now`](../fn.now.md "fn laravel::now"), so time travel in a test changes them. An update truncates them to the connection’s [`time_precision`](../config/database/struct.ConnectionConfig.md#method.time_precision "method laravel::config::database::ConnectionConfig::time_precision"), as the database stores them, so the model equals its fresh copy. A create or an update that sets a timestamp keeps that value.

A model query’s `update`, `increment`, and `decrement` set `updated_at` unless the values set it. Its `upsert` sets both timestamps on new rows and `updated_at` on updated rows. Its `insert` sets neither.

On MariaDB, a create needs version 10.5 or later.

Each write of one model dispatches [`Created`](struct.Created.md "struct laravel::model::Created"), [`Updated`](struct.Updated.md "struct laravel::model::Updated"), or [`Deleted`](struct.Deleted.md "struct laravel::model::Deleted") after the write. A listener’s error reaches the code that wrote the model, after the write. `quietly` on a create with related models mutes the events of every row it creates.

A [`Queueable`](../queue/derive.Queueable.md "derive laravel::queue::Queueable") job, a queued listener’s event, or a callback may hold a model, which the queue stores as its key. A queued listener may take [`Created`](struct.Created.md "struct laravel::model::Created") and [`Updated`](struct.Updated.md "struct laravel::model::Updated"), but not [`Deleted`](struct.Deleted.md "struct laravel::model::Deleted"), because the row no longer exists:

[ⓘ](attr.model.md)

``` rust
use laravel::event::{Event, listener};

#[listener(queued)]
async fn archive(event: Event<Deleted<User>>) {}
```
