> Laravel Rust 0.1.4 · `laravel::model::ManyToMany` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.ManyToMany.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#55)

[laravel](../index.md)::[model](index.md)

# Struct ManyToMany 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#55)

``` rust
pub struct ManyToMany<P, N, J = ()>where
    P: Model,
    N: Model,{ /* private fields */ }
```

The related models of one parent through a `#[belongs_to_many]` relation, such as `post.tags()`.

The value queries the related models and writes to the join table that links them. It derefs to the query, so `post.tags().get()` and `post.tags().count()` work. Call [`query`](#method.query "method laravel::model::ManyToMany::query") to add clauses.

``` rust
use laravel::model::{BelongsToMany, model};

#[model]
pub struct Post {
    pub id: i64,
    #[belongs_to_many]
    pub tags: BelongsToMany<Tag>,
}

#[model]
pub struct Tag {
    pub id: i64,
    pub name: String,
}

post.tags().attach([1, 2]).await?;

let changes = post.tags().sync([2, 3]).await?;
assert_eq!((changes.attached, changes.detached), (vec![3], vec![1]));

let tags: Vec<Tag> = post.tags().query().order_by(Tag::name).get().await?;
```

The third type parameter is the relation’s [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow"), or `()` when the relation has none. With a join row, [`joined`](#method.joined "method laravel::model::ManyToMany::joined") queries the related models together with their join rows.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#80)

### impl\<P, N, J\> [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#103)

#### `pub fn query(self) -> Builder<N>`

Returns the query of the related models, so you can add clauses to it.

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#121)

#### `pub fn create(&self) -> <N as Model>::Create`

Starts a create of a related row, like [`Builder::create`](../db/struct.Builder.md#method.create "method laravel::db::Builder::create"), and attaches the row after inserting it.

The insert and the attach run in one transaction.

``` rust
let tag = post.tags().create().name("Rust").await?;
```

<a id="method.create_many"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#132)

#### `pub fn create_many<V>( &self, creates: impl IntoIterator<Item = V>, ) -> CreateMany<N>`

where V: [IntoCreate](trait.IntoCreate.md)\<N\>,

Creates a related row from each of `creates` and attaches each one, like [`Self::create`](#method.create "method laravel::model::ManyToMany::create"), in one transaction.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the same errors as a create and [`Self::attach`](#method.attach "method laravel::model::ManyToMany::attach"). An error rolls back every row.

<a id="method.attach"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#180)

#### `pub fn attach<K>( &self, related: K, ) -> impl Future<Output = Result<(), Error>> + Send + use<P, N, J, K>`

where K: [IntoKeys](trait.IntoKeys.md)\<N, \<J as JoinItem\<N\>\>::Values\>,

Inserts a join row for each of `related`, without checking for existing rows.

A pair of related models and [`Values`](../db/struct.Values.md "struct laravel::db::Values") also sets the values on their join rows:

``` rust
use laravel::db;

post.tags().attach((&rust, db::values! { pinned: true })).await?;

post.tags()
    .attach([
        (&rust, db::values! { pinned: true }),
        (&laravel, db::values! { pinned: false }),
    ])
    .await?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the query fails, such as when a unique index on the join table already has the row.

<a id="method.detach"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#249)

#### `pub fn detach<K>( &self, related: K, ) -> impl Future<Output = Result<u64, Error>> + Send + use<P, N, J, K>`

where K: [IntoKeys](trait.IntoKeys.md)\<N, \<J as JoinItem\<N\>\>::Values\>,

Deletes the join rows of `related` and returns the number of deleted rows.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when the query fails.

<a id="method.sync"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#280)

#### `pub fn sync<K>( &self, related: K, ) -> impl Future<Output = Result<SyncChanges<<N as Model>::Key>, Error>> + Send + use<P, N, J, K>`

where K: [IntoKeys](trait.IntoKeys.md)\<N, \<J as JoinItem\<N\>\>::Values\>,

Links the parent to exactly `related`, and returns the keys it attached, detached, and updated.

The method attaches the models in `related` that aren’t linked yet, and detaches the linked models that aren’t in `related`. When two syncs of one parent run at the same time, both can attach the same key.

A pair of related models and [`Values`](../db/struct.Values.md "struct laravel::db::Values") sets the values on their join rows. The method sets them on the rows it attaches and on the rows that were already linked, which it lists in `updated`.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when a query fails. Writes made before the error remain in the database.

<a id="method.toggle"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#311)

#### `pub fn toggle<K>( &self, related: K, ) -> impl Future<Output = Result<SyncChanges<<N as Model>::Key>, Error>> + Send + use<P, N, J, K>`

where K: [IntoKeys](trait.IntoKeys.md)\<N, \<J as JoinItem\<N\>\>::Values\>,

Detaches the models in `related` that are linked, attaches the others, and returns the keys of each.

A pair of related models and [`Values`](../db/struct.Values.md "struct laravel::db::Values") sets the values on the join rows that it attaches.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when a query fails. Writes made before the error remain in the database.

<a id="method.update_join_row"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#349)

#### `pub fn update_join_row<K, V>( &self, related: K, values: V, ) -> impl Future<Output = Result<u64, Error>> + Send + use<P, N, J, K, V>`

where K: [IntoKeys](trait.IntoKeys.md)\<N, \<J as JoinItem\<N\>\>::Values\>, V: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<\<J as JoinItem\<N\>\>::Values\>,

Sets `values` on the join row of `related`, and returns the number of rows it changed.

When `related` is a list, the method sets the values on the join row of each model. Values that set no column, such as a fill struct whose `Sometimes` fields the request all left out, run no query, leave `updated_at` unchanged, and return 0.

``` rust
post.tags().update_join_row(&tag, laravel::db::values! { pinned: true }).await?;
```

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the query fails.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#482)

### impl\<P, N, J\> [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

<a id="method.joined"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#503)

#### `pub fn joined(self) -> JoinedQuery<N, J>`

Returns a query of the related models with their join rows, which returns [`Joined`](struct.Joined.md "struct laravel::model::Joined") items.

Add clauses with [`JoinedQuery::query`](struct.JoinedQuery.md#method.query "method laravel::model::JoinedQuery::query"):

``` rust
let roles: Vec<Joined<Role, Membership>> = user
    .roles()
    .joined()
    .query(|roles| roles.order_by(Role::name))
    .get()
    .await?;
```

<a id="deref-methods-Builder%3CN%3E"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Builder](../db/struct.Builder.md)\<N\>\>

<a id="deref-methods-Builder%3CN%3E-1"></a>

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#145)

#### `pub fn get<T>(&self) -> impl Future<Output = Result<Vec<T>, Error>> + use<T>`

where T: [FromRow](../db/trait.FromRow.md),

Run the query and map every row with [`FromRow`](../db/trait.FromRow.md "trait laravel::db::FromRow").

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow)]
struct User {
    id: i64,
    name: String,
}

let users: Vec<User> = db::table("users").filter(col("active").eq(true)).get().await?;
let names: Vec<String> = db::table("users").select(["name"]).get().await?;
```

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#156)

#### `pub fn first<T>( &self, ) -> impl Future<Output = Result<Option<T>, Error>> + use<T>`

where T: [FromRow](../db/trait.FromRow.md),

Run the query and return the first row, or `None` when no row matches.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#176)

#### `pub fn find<T>( &self, id: impl IntoExpr, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return the row whose `id` column equals `id`, or `None` when no row has that `id`.

``` rust
let user: Option<User> = db::table("users").find(42).await?;
```

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.sole"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#191)

#### `pub fn sole<T>(&self) -> impl Future<Output = Result<T, Error>> + use<T>`

where T: [FromRow](../db/trait.FromRow.md),

Run the query and return the only matching row.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails with [`RecordNotFound`](../db/struct.RecordNotFound.md "struct laravel::db::RecordNotFound") when no row matches, which responds with a 404, and with [`MultipleRecordsFound`](../db/struct.MultipleRecordsFound.md "struct laravel::db::MultipleRecordsFound") when several rows match, which responds with a 500. To tell them apart, check `error.is::<db::RecordNotFound>()`. Also fails when the query’s connection can’t be resolved, when the query fails, or when the row doesn’t map into `T`.

<a id="method.value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#225)

#### `pub fn value<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return one column of the first row, or `None` when no row matches or the value is NULL.

If the query’s select already returns `column`, such as under an alias, the query keeps its select. Otherwise it selects only `column`.

``` rust
use laravel::db::{self, col};

let email: Option<String> = db::table("users")
    .filter(col("name").eq("Taylor"))
    .value("email")
    .await?;
```

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.pluck"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#256)

#### `pub fn pluck<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Vec<T>, Error>> + Send>>`

where T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run the query and return one column of every row. Use `Option<T>` when the column can be NULL.

If the query’s select already returns `column`, such as under an alias, the query keeps its select. Otherwise it selects only `column`.

``` rust
use laravel::db::{self, col};

let titles: Vec<String> = db::table("posts")
    .filter(col("featured").eq(true))
    .pluck("title")
    .await?;

let headlines: Vec<String> = db::table("posts")
    .select([db::raw!("upper(title)").alias("headline")])
    .pluck("headline")
    .await?;
```

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#343)

#### `pub fn exists(&self) -> impl Future<Output = Result<bool, Error>> + use<M>`

Return whether any row matches the query.

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#360)

#### `pub fn count(&self) -> impl Future<Output = Result<u64, Error>> + use<M>`

Return the number of matching rows. When the query has `distinct`, grouping, `having`, a limit, or an offset, `count` counts the rows that the query returns.

<a id="errors-13"></a>

##### [§](#errors-13)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#371)

#### `pub fn min<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the smallest value of a column, or `None` when no row matches.

<a id="errors-14"></a>

##### [§](#errors-14)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#381)

#### `pub fn max<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the largest value of a column, or `None` when no row matches.

<a id="errors-15"></a>

##### [§](#errors-15)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#406)

#### `pub fn sum<T>( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Return the sum of a column, or `None` when no row matches.

A sum of integers decodes into `i64` or [`Decimal`](../numeric/struct.Decimal.md "struct laravel::numeric::Decimal") on every driver, even though PostgreSQL and MySQL compute it as a decimal.

``` rust
use laravel::db::{self, col};
use laravel::numeric::Decimal;

let revenue: Option<Decimal> = db::table("orders")
    .filter(col("status").eq("paid"))
    .sum("total")
    .await?;
```

<a id="errors-16"></a>

##### [§](#errors-16)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when the value doesn’t decode into `T`.

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#421)

#### `pub fn avg( &self, column: impl IntoColumn, ) -> Pin<Box<dyn Future<Output = Result<Option<f64>, Error>> + Send>>`

Return the average of a column as a float, or `None` when no row matches.

``` rust
let rating: Option<f64> = laravel::db::table("reviews").avg("stars").await?;
```

<a id="errors-17"></a>

##### [§](#errors-17)Errors

Fails when the query’s connection can’t be resolved or when the query fails.

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#466)

#### `pub fn cursor<T>(&self) -> Pin<Box<dyn Stream<Item = Result<T, Error>> + Send>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream the rows of one query, mapping each row into `T`, without loading every row into memory.

``` rust
use laravel::db;
use laravel::stream::TryStreamExt;

let mut emails = db::table("users").select(["email"]).cursor::<String>();

while let Some(email) = emails.try_next().await? {
    println!("{email}");
}
```

<a id="errors-18"></a>

##### [§](#errors-18)Errors

The stream yields an error when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.chunk"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#493)

#### `pub fn chunk<T>( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<T>, Error>> + Send>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream pages of `size` rows, fetching each page with a limit and an offset.

The query needs an `order_by` so that pages don’t overlap. The stream fetches each page only when you poll it for that page, so your loop body runs between the queries. If the loop body changes which rows the query matches, use [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id") instead.

``` rust
use laravel::db;
use laravel::stream::TryStreamExt;

let mut total = 0;
let mut pages = db::table("users").select(["email"]).order_by("id").chunk::<String>(100);
while let Some(emails) = pages.try_next().await? {
    total += emails.len();
}
```

<a id="errors-19"></a>

##### [§](#errors-19)Errors

When the query has no `order_by` or `size` is 0, the stream’s first item is an error and no query runs. The stream ends after the first error from a query or from mapping a row.

<a id="method.chunk_by_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#567)

#### `pub fn chunk_by_id<T>( &self, size: u64, key: impl Into<Order>, ) -> Pin<Box<dyn Stream<Item = Result<Vec<T>, Error>> + Send>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream pages of `size` rows ordered by an integer key column. Each page starts after the last key of the previous page, so the pages stay correct when the loop body updates or deletes rows.

Pass the column name for ascending keys, or `col("id").desc()` for descending keys. The selected columns must include the key column, and `chunk_by_id` replaces the query’s ordering.

``` rust
use laravel::db::{self, col, values};
use laravel::stream::TryStreamExt;

#[derive(db::FromRow)]
struct User {
    id: i64,
}

let mut pages = db::table("users")
    .filter(col("active").eq(false))
    .chunk_by_id::<User>(100, "id");

while let Some(users) = pages.try_next().await? {
    let ids: Vec<i64> = users.iter().map(|user| user.id).collect();

    db::table("users")
        .filter(col("id").is_in(&ids))
        .update(values! { archived: true })
        .await?;
}
```

<a id="errors-20"></a>

##### [§](#errors-20)Errors

When `size` is 0 or the key isn’t a column name, the stream’s first item is an error and no query runs. The stream ends after the first error from a query, from decoding a key, or from mapping a row.

<a id="method.lazy_by_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#659)

#### `pub fn lazy_by_id<T>( &self, size: u64, key: impl Into<Order>, ) -> Pin<Box<dyn Stream<Item = Result<T, Error>> + Send>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Stream rows one at a time, fetching them in pages of `size` as [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id") does.

The key follows the same rules. Pass a column name for ascending keys, or `col("id").desc()` for descending keys.

``` rust
use laravel::db::{self, col};
use laravel::stream::TryStreamExt;

#[derive(db::FromRow)]
struct User {
    id: i64,
    email: String,
}

let mut newest_first = db::table("users").lazy_by_id::<User>(500, col("id").desc());
while let Some(user) = newest_first.try_next().await? {
    println!("{}", user.email);
}
```

<a id="errors-21"></a>

##### [§](#errors-21)Errors

The stream yields the same errors as [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#695)

#### `pub fn insert<R>( &self, rows: R, ) -> impl Future<Output = Result<u64, Error>> + use<R>`

where R: [IntoRows](../db/trait.IntoRows.md),

Insert one row, or several rows from an array or a `Vec`, and return the number of rows inserted. Inserting no rows runs no query.

``` rust
use laravel::db::{self, values};

db::table("users").insert([
    values! { name: "Taylor", votes: 0 },
    values! { name: "Abigail", votes: 3 },
]).await?;
```

<a id="errors-22"></a>

##### [§](#errors-22)Errors

Fails when the rows have different columns or when the query fails.

<a id="method.insert_or_ignore"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#705)

#### `pub fn insert_or_ignore<R>( &self, rows: R, ) -> impl Future<Output = Result<u64, Error>> + use<R>`

where R: [IntoRows](../db/trait.IntoRows.md),

Insert rows, skipping rows that would violate a unique index, and return the number of rows inserted.

<a id="errors-23"></a>

##### [§](#errors-23)Errors

Fails when the rows have different columns or when the query fails.

<a id="method.upsert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#741)

#### `pub fn upsert<R, K, U>( &self, rows: R, unique_by: K, updates: U, ) -> impl Future<Output = Result<u64, Error>> + use<R, K, U>`

where R: [IntoRows](../db/trait.IntoRows.md), K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoColumn](../db/trait.IntoColumn.md), U: [IntoUpdates](../db/trait.IntoUpdates.md),

Insert rows, and update the existing rows that conflict with them on the `unique_by` columns instead.

`updates` is either a list of the columns to copy from the incoming row, or a [`Values`](../db/struct.Values.md "struct laravel::db::Values") map that may use [`excluded`](../db/fn.excluded.md "fn laravel::db::excluded") to read the incoming value. `upsert` returns the driver’s count of affected rows, and MySQL counts each updated row twice.

``` rust
use laravel::db::{self, values};

db::table("flights")
    .upsert(
        [
            values! { departure: "Oakland", destination: "San Diego", price: 99 },
            values! { departure: "Chicago", destination: "New York", price: 150 },
        ],
        ["departure", "destination"],
        ["price"],
    )
    .await?;
```

MySQL updates the rows that conflict on any unique index, whatever `unique_by` names, and needs version 8.0.19 or later. PostgreSQL and SQLite need a unique index on exactly the `unique_by` columns.

<a id="errors-24"></a>

##### [§](#errors-24)Errors

Fails when `unique_by` or `updates` is empty, when the rows have different columns, or when the query fails.

<a id="method.insert_using"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#808)

#### `pub fn insert_using<K, N>( &self, columns: K, query: Builder<N>, ) -> impl Future<Output = Result<u64, Error>> + use<K, N>`

where K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoColumn](../db/trait.IntoColumn.md),

Insert the rows that `query` returns, and return the number of rows inserted.

`columns` names the columns to fill, in the order that `query` selects them. If `columns` is empty, the selected values fill the table’s columns in order. `query` runs on this query’s connection.

``` rust
use laravel::db::{self, col};

let inactive = db::table("users")
    .select(["id", "email"])
    .filter(col("active").eq(false));

let archived = db::table("archived_users")
    .insert_using(["user_id", "email"], inactive)
    .await?;
```

<a id="errors-25"></a>

##### [§](#errors-25)Errors

Fails when a column isn’t a plain column name or when the query fails.

<a id="method.insert_get_id"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#843)

#### `pub fn insert_get_id( &self, row: Values, column: &str, ) -> impl Future<Output = Result<i64, Error>> + use<>`

Insert one row and return the value of its integer key column, `column`.

On PostgreSQL and SQLite, the insert reads the key with `returning`. On MySQL and MariaDB, it reads the row’s auto-increment value.

``` rust
use laravel::db::{self, values};

let id = db::table("users")
    .insert_get_id(values! { name: "Taylor", email: "taylor@example.com" }, "id")
    .await?;
```

<a id="errors-26"></a>

##### [§](#errors-26)Errors

Fails when the insert returns no key or when the query fails.

<a id="method.update_or_insert"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#879)

#### `pub fn update_or_insert( &self, attributes: Values, values: Values, ) -> impl Future<Output = Result<(), Error>> + use<>`

Update the rows that match `attributes` with `values`. If no row matches, insert `attributes` and `values` together as a new row.

`update_or_insert` checks for a match and then writes in a separate query, so two concurrent callers may both insert a row. Use [`Self::upsert`](../db/struct.Builder.md#method.upsert "method laravel::db::Builder::upsert") for an atomic write.

``` rust
use laravel::db::{self, values};

db::table("users")
    .update_or_insert(values! { email: "taylor@example.com" }, values! { name: "Taylor" })
    .await?;
```

<a id="errors-27"></a>

##### [§](#errors-27)Errors

Fails in the same cases as [`Self::update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update") and [`Self::insert`](../db/struct.Builder.md#method.insert "method laravel::db::Builder::insert").

<a id="method.truncate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#981)

#### `pub fn truncate(&self) -> impl Future<Output = Result<(), Error>> + use<M>`

Delete every row of the table and reset its auto-increment counter. On PostgreSQL, `truncate` also truncates the tables whose foreign keys reference this table. On SQLite, `truncate` deletes the rows and resets the counter in a transaction or savepoint.

<a id="errors-28"></a>

##### [§](#errors-28)Errors

Fails when the query’s source isn’t a table or when the query fails. On SQLite, also fails when the transaction cannot start or a transaction guard rejects it.

<a id="method.to_sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1057)

#### `pub fn to_sql(&self) -> Result<Sql, Error>`

Return the SQL and bindings that this query runs as a select on its connection, for debugging and tests.

``` rust
use laravel::config::database::{ConnectionConfig, Database};
use laravel::db::{DatabaseManager, Value, col};

let connection = DatabaseManager::new(&Database::default(), "/tmp")
    .connect(ConnectionConfig::new("sqlite::memory:"))?;

let sql = connection.table("users").filter(col("votes").gt(100)).to_sql()?;

assert_eq!(sql.text(), "select * from `users` where `votes` > ?");

let votes: Value = 100.into();
assert_eq!(sql.bindings(), [votes]);
```

<a id="errors-29"></a>

##### [§](#errors-29)Errors

Fails when the query’s connection can’t be resolved or when the query can’t compile.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1363)

#### `pub fn update( &self, values: Values, ) -> impl Future<Output = Result<u64, Error>> + use<>`

Update the matching rows and return how many rows changed.

Each value is an expression, so `col("votes") + 1` increments the column. A JSON path key, such as `"options->theme"`, sets one key of a JSON column.

``` rust
use laravel::db::{self, col, values};

db::table("users")
    .filter(col("id").eq(1))
    .update(values! { votes: col("votes") + 1, "options->theme": "dark" })
    .await?;
```

<a id="errors-30"></a>

##### [§](#errors-30)Errors

Fails when `values` is empty, when the query has joins, a `having`, a union, an ordering, a limit, or an offset, or when the query fails.

<a id="method.increment"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1372)

#### `pub fn increment<A>( &self, column: &str, amount: A, ) -> impl Future<Output = Result<u64, Error>> + use<A>`

where A: [IntoExpr](../db/trait.IntoExpr.md),

Add `amount` to a column of the matching rows, and return how many rows changed.

<a id="errors-31"></a>

##### [§](#errors-31)Errors

Fails in the same cases as [`Self::update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update").

<a id="method.decrement"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1381)

#### `pub fn decrement<A>( &self, column: &str, amount: A, ) -> impl Future<Output = Result<u64, Error>> + use<A>`

where A: [IntoExpr](../db/trait.IntoExpr.md),

Subtract `amount` from a column of the matching rows, and return how many rows changed.

<a id="errors-32"></a>

##### [§](#errors-32)Errors

Fails in the same cases as [`Self::update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update").

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1391)

#### `pub fn delete(&self) -> impl Future<Output = Result<u64, Error>> + use<>`

Delete the matching rows and return how many rows were deleted.

<a id="errors-33"></a>

##### [§](#errors-33)Errors

Fails when the query has joins, a `having`, a union, an ordering, a limit, or an offset, or when the query fails.

<a id="method.create-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#797)

#### `pub fn create(&self) -> <M as Model>::Create`

Starts a create of a row, like the model’s `create`.

When the query is a relation’s query, such as `post.comments()`, the create also sets the foreign key. The foreign key replaces any value that the create sets for the same column.

``` rust
let comment = post
    .comments()
    .create()
    .body("Great post!")
    .user_id(user.id)
    .await?;

assert_eq!(comment.post_id, post.id);
```

<a id="method.create_many-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/create.rs#807)

#### `pub fn create_many<V>( &self, creates: impl IntoIterator<Item = V>, ) -> CreateMany<M>`

where V: [IntoCreate](trait.IntoCreate.md)\<M\>,

Creates a row from each of `creates` in one transaction, like [`Self::create`](../db/struct.Builder.md#method.create "method laravel::db::Builder::create").

<a id="errors-34"></a>

##### [§](#errors-34)Errors

Returns the same errors as a single create. An error rolls back every row.

<a id="method.get-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#189)

#### `pub fn get(&self) -> impl Future<Output = Result<Vec<M>, Error>> + Send + use<M>`

Runs the query and returns every matching model.

``` rust
let users: Vec<User> = User::query().filter(User::votes.gt(100)).get().await?;
```

<a id="errors-35"></a>

##### [§](#errors-35)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#223)

#### `pub fn paginate(&self, per_page: u64) -> Paginate<Paginator<M>>`

Counts the matching models, then fetches the requested page of `per_page` models with the query’s relations loaded.

The page number comes from the current request’s `page` query parameter. A `per_page` of 0 counts as 1. When the page is past the last match, the method only runs the count.

``` rust
let posts = Post::query().order_by(Post::id.desc()).paginate(15).await?;
```

<a id="errors-36"></a>

##### [§](#errors-36)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.simple_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#239)

#### `pub fn simple_paginate(&self, per_page: u64) -> Paginate<SimplePaginator<M>>`

Fetches the requested page of `per_page` models with the query’s relations loaded, without counting every matching model.

The method fetches one more model than the page holds, to learn whether another page follows.

<a id="errors-37"></a>

##### [§](#errors-37)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.cursor_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#280)

#### `pub fn cursor_paginate(&self, per_page: u64) -> Paginate<CursorPaginator<M>>`

Fetches the page of `per_page` models that follows the current request’s `cursor` query parameter, with the query’s relations loaded.

A page’s cursor holds the values of the ordered columns for the page’s last model, so the next page starts after that model. A query without `order_by` orders by the model’s key. [`Builder::cursor_paginate`](../db/struct.Builder.md#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") describes the cursor in more detail.

``` rust
let posts = Post::query()
    .order_by(Post::created_at.desc())
    .order_by(Post::id.desc())
    .cursor_paginate(15)
    .await?;
```

<a id="errors-38"></a>

##### [§](#errors-38)Errors

Returns an error before running any query in these cases:

- The query has a `union`.
- The query orders by a column of an `Option` type.
- The query orders by an expression that isn’t a column or a select alias.
- The query orders by two columns that a row holds under one name, such as `posts.id` and `users.id`.

After the query runs, it returns an error when a row lacks an ordered column or holds NULL in one. For example, a row lacks a joined table’s column when the query doesn’t select it. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#312)

#### `pub fn first( &self, ) -> impl Future<Output = Result<Option<M>, Error>> + Send + use<M>`

Returns the first matching model, or `None` when no row matches.

<a id="errors-39"></a>

##### [§](#errors-39)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#341)

#### `pub fn first_or_fail( &self, ) -> impl Future<Output = Result<M, Error>> + Send + use<M>`

Returns the first matching model, or an error when no row matches.

``` rust
let flight = Flight::query().filter(Flight::legs.gt(3)).first_or_fail().await?;
```

<a id="errors-40"></a>

##### [§](#errors-40)Errors

Returns [`ModelNotFound`](struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when no row matches. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#369)

#### `pub fn find<K>( &self, key: K, ) -> impl Future<Output = Result<Option<M>, Error>> + Send + use<M, K>`

where K: [ComparableTo](trait.ComparableTo.md)\<\<M as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\>,

Returns the model whose key is `key`, or `None` when no row has the key.

The key may be any value that the key column’s [`eq`](struct.Column.md#method.eq "method laravel::model::Column::eq") accepts, such as a `&str` for a `String` key.

``` rust
let user: Option<User> = User::query().find(42).await?;
```

<a id="errors-41"></a>

##### [§](#errors-41)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#381)

#### `pub fn find_or_fail<K>( &self, key: K, ) -> impl Future<Output = Result<M, Error>> + Send + use<M, K>`

where K: [ComparableTo](trait.ComparableTo.md)\<\<M as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\>,

Returns the model whose key is `key`, or an error when no row has the key.

<a id="errors-42"></a>

##### [§](#errors-42)Errors

Returns [`ModelNotFound`](struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when no row has the key. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find_many"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#395)

#### `pub fn find_many<K>( &self, keys: K, ) -> impl Future<Output = Result<Vec<M>, Error>> + Send + use<M, K>`

where K: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<K as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [Borrow](https://doc.rust-lang.org/nightly/core/borrow/trait.Borrow.html)\<\<M as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\> + [IntoExpr](../db/trait.IntoExpr.md),

Returns the models whose keys are in `keys`, in the order the database returns them.

<a id="errors-43"></a>

##### [§](#errors-43)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.pluck-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#423)

#### `pub fn pluck<C, T>( &self, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<Vec<T>, Error>> + Send>>`

where C: QueryTable\<M\>, T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Returns one column of every matching row, as the column’s type.

An `Option` column returns `None` for each NULL. On a union of model queries, the values come from the combined rows, after the union’s ordering, limit, and offset. A query of a `#[belongs_to_many]` relation’s related models may also pluck a column of the relation’s [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow"), such as `Membership::expires_at`.

``` rust
let slugs = Post::query().filter(Post::featured.eq(true)).pluck(Post::slug).await?;
```

<a id="errors-44"></a>

##### [§](#errors-44)Errors

Returns an error when the connection can’t be resolved, the query fails, or a value can’t be decoded.

<a id="method.value-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#449)

#### `pub fn value<C, T>( &self, column: Column<C, T>, ) -> Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send>>`

where C: QueryTable\<M\>, T: [Decode](../db/trait.Decode.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Returns the first row’s value of one column, as the column’s type, or `None` when no row matches.

An `Option` column returns `Some(None)` when the value is NULL. Like [`pluck`](../db/struct.Builder.md#method.pluck "method laravel::db::Builder::pluck"), it also accepts a join row’s column.

``` rust
let slug = Post::query().filter(Post::id.eq(1)).value(Post::slug).await?;
```

<a id="errors-45"></a>

##### [§](#errors-45)Errors

Returns an error when the connection can’t be resolved, the query fails, or a value can’t be decoded.

<a id="method.sole-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#466)

#### `pub fn sole(&self) -> impl Future<Output = Result<M, Error>> + Send + use<M>`

Returns the only matching model, or an error when no row or several rows match.

<a id="errors-46"></a>

##### [§](#errors-46)Errors

Returns [`RecordNotFound`](../db/struct.RecordNotFound.md "struct laravel::db::RecordNotFound"), which responds with a `404`, when no row matches. Returns [`MultipleRecordsFound`](../db/struct.MultipleRecordsFound.md "struct laravel::db::MultipleRecordsFound"), which responds with a `500`, when several rows match. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.cursor-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#526)

#### `pub fn cursor(&self) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams the matching models from one query, without loading them all into memory.

<a id="errors-47"></a>

##### [§](#errors-47)Errors

Returns an error when the query loads relations, because `cursor` reads one row at a time. Use [`Self::lazy_by_id`](../db/struct.Builder.md#method.lazy_by_id "method laravel::db::Builder::lazy_by_id") to load relations instead. It also returns the same errors as [`Builder::cursor`](../db/struct.Builder.md#method.cursor "method laravel::db::Builder::cursor").

<a id="method.chunk-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#543)

#### `pub fn chunk( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models, fetched with a limit and an offset.

Like [`Builder::chunk`](../db/struct.Builder.md#method.chunk "method laravel::db::Builder::chunk"), the query needs an `order_by`.

<a id="errors-48"></a>

##### [§](#errors-48)Errors

Returns the same errors as [`Builder::chunk`](../db/struct.Builder.md#method.chunk "method laravel::db::Builder::chunk").

<a id="method.chunk_by_id-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#573)

#### `pub fn chunk_by_id( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models ordered by their integer key.

Each page starts after the last key of the previous page, so the pages stay correct when the loop body updates or deletes rows. The method replaces the query’s ordering.

``` rust
use laravel::stream::TryStreamExt;

let mut pages = User::query().filter(User::active.eq(false)).chunk_by_id(100);

while let Some(users) = pages.try_next().await? {
    for user in users {
        user.delete().await?;
    }
}
```

<a id="errors-49"></a>

##### [§](#errors-49)Errors

Returns the same errors as [`Builder::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id"), and an error when the key isn’t an integer.

<a id="method.chunk_by_id_desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#584)

#### `pub fn chunk_by_id_desc( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<Vec<M>, Error>> + Send>>`

Streams pages of `size` models like [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id"), but from the largest key down, so the newest rows come first.

<a id="errors-50"></a>

##### [§](#errors-50)Errors

Returns the same errors as [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.lazy_by_id-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#594)

#### `pub fn lazy_by_id( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams models one at a time, fetched in pages of `size` like [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="errors-51"></a>

##### [§](#errors-51)Errors

Returns the same errors as [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.lazy_by_id_desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/query.rs#619)

#### `pub fn lazy_by_id_desc( &self, size: u64, ) -> Pin<Box<dyn Stream<Item = Result<M, Error>> + Send>>`

Streams models one at a time from the largest key down, fetched in pages of `size` like [`Self::chunk_by_id_desc`](../db/struct.Builder.md#method.chunk_by_id_desc "method laravel::db::Builder::chunk_by_id_desc").

``` rust
use laravel::stream::TryStreamExt;

let mut newest_first = Post::query().lazy_by_id_desc(500);

while let Some(post) = newest_first.try_next().await? {
    println!("{}", post.title);
}
```

<a id="errors-52"></a>

##### [§](#errors-52)Errors

Returns the same errors as [`Self::chunk_by_id`](../db/struct.Builder.md#method.chunk_by_id "method laravel::db::Builder::chunk_by_id").

<a id="method.update-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#570)

#### `pub fn update(&self) -> <M as Model>::MassUpdate`

Starts an update of every row that the query matches, without loading the rows.

Set the columns with the model’s setters, then await the update to get the number of rows it changed. The update also sets `updated_at`, unless a setter does. It runs no hooks and dispatches no events. [`update!`](super::update) builds the same update from a struct literal.

``` rust
let featured: u64 = Post::query()
    .filter(Post::votes.gt(100))
    .update()
    .featured(true)
    .await?;
```

When the query joins other tables, such as a `#[belongs_to_many]` relation’s query, or orders, limits, or offsets, the update changes the rows whose keys the query selects.

<a id="errors-53"></a>

##### [§](#errors-53)Errors

Returns an error when the query has a `having` or a union, or when the query fails. A setter’s value fails the same way it does in a model’s update, such as a password that can’t be hashed.

<a id="method.update_values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#602)

#### `pub fn update_values( &self, values: Values, ) -> impl Future<Output = Result<u64, Error>> + use<M>`

Updates every row that the query matches with `values`, and returns the number of rows it changed.

The compiler doesn’t check the columns and values in `values`. Use this method for writes that the model’s setters can’t express, such as one key of a JSON column or a value that SQL computes. It sets `updated_at` unless `values` does. It runs no hooks and dispatches no events, and it handles joins and subqueries like [`update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update"). Empty `values` run no query.

``` rust
use laravel::db::{col, values};

Post::query()
    .filter(Post::votes.gt(100))
    .update_values(values! { "options->theme": "dark", score: col("votes") * 2 })
    .await?;
```

<a id="errors-54"></a>

##### [§](#errors-54)Errors

Returns the same errors as [`update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update"), and an error when the database rejects a column or a value.

<a id="method.delete-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#633)

#### `pub fn delete(&self) -> impl Future<Output = Result<u64, Error>> + use<M>`

Deletes every row that the query matches, without loading the rows, and returns the number of deleted rows.

The delete runs no hooks and dispatches no events. When the query joins other tables, filters with a subquery, orders, limits, or offsets, it deletes the rows whose keys the query selects, like [`update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update"). Examples include a `#[belongs_to_many]` relation’s query and `Post::query().oldest(Post::created_at).limit(1000)`.

``` rust
let deleted: u64 = user.posts().filter(Post::votes.lt(-10)).delete().await?;
```

<a id="errors-55"></a>

##### [§](#errors-55)Errors

Returns an error when the query has a `having` or a union, or when the query fails.

<a id="method.increment-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#644)

#### `pub fn increment<T>( &self, column: Column<M, T>, amount: T, ) -> <M as Model>::MassUpdate`

where T: [Add](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html)\<Output = T\> + [IntoExpr](../db/trait.IntoExpr.md),

Starts an update that adds `amount` to `column` in every row the query matches, as `column = column + amount`.

<a id="errors-56"></a>

##### [§](#errors-56)Errors

Returns the same errors as [`update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update").

<a id="method.decrement-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/update.rs#657)

#### `pub fn decrement<T>( &self, column: Column<M, T>, amount: T, ) -> <M as Model>::MassUpdate`

where T: [Sub](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html)\<Output = T\> + [IntoExpr](../db/trait.IntoExpr.md),

Starts an update that subtracts `amount` from `column` in every row the query matches, as `column = column - amount`.

<a id="errors-57"></a>

##### [§](#errors-57)Errors

Returns the same errors as [`update`](../db/struct.Builder.md#method.update "method laravel::db::Builder::update").

<a id="method.paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#43)

#### `pub fn paginate<T>(&self, per_page: u64) -> Paginate<Paginator<T>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Count the matching rows, then fetch the requested page of `per_page` rows and map each row with [`FromRow`](../db/trait.FromRow.md "trait laravel::db::FromRow").

The page number comes from the current request’s `page` query parameter, and a `per_page` of 0 fetches 1 row per page. When no row matches, `paginate` runs only the count. Order the query so that each row appears on exactly one page.

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow, serde::Serialize)]
struct User {
    id: i64,
    name: String,
}

let users = db::table("users")
    .filter(col("active").eq(true))
    .order_by("name")
    .paginate::<User>(15)
    .await?;

let admins = db::table("users")
    .order_by("name")
    .paginate::<User>(15)
    .page_name("admins")
    .await?;
```

<a id="errors-58"></a>

##### [§](#errors-58)Errors

Fails when the query’s connection can’t be resolved, when a query fails, or when a row doesn’t map into `T`.

<a id="method.simple_paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#58)

#### `pub fn simple_paginate<T>(&self, per_page: u64) -> Paginate<SimplePaginator<T>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Fetch the requested page of `per_page` rows and map each row with [`FromRow`](../db/trait.FromRow.md "trait laravel::db::FromRow"), without counting every matching row.

`simple_paginate` fetches one row more than the page holds, to learn whether another page follows. It reads the page number from the request, as [`Self::paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate") does.

<a id="errors-59"></a>

##### [§](#errors-59)Errors

Fails when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="method.cursor_paginate-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/query.rs#98)

#### `pub fn cursor_paginate<T>(&self, per_page: u64) -> Paginate<CursorPaginator<T>>`

where T: [FromRow](../db/trait.FromRow.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Fetch the page of `per_page` rows after the current request’s `cursor` query parameter, and map each row with [`FromRow`](../db/trait.FromRow.md "trait laravel::db::FromRow").

A page’s cursor holds the values of the ordered columns of its last row, so the next page starts after that row without counting or skipping rows. Rows inserted while a reader pages through the results don’t shift the pages.

Order the query by columns that can’t be NULL and that together hold a different value for each row, such as `created_at` and then `id`, and select those columns. An ordered column may be a select alias. If the request has no cursor, or its text isn’t a cursor of this ordering, the query fetches the first page.

``` rust
use laravel::db::{self, col};

#[derive(db::FromRow, serde::Serialize)]
struct Post {
    id: i64,
    title: String,
}

let posts = db::table("posts")
    .order_by(col("id").desc())
    .cursor_paginate::<Post>(15)
    .await?;
```

<a id="errors-60"></a>

##### [§](#errors-60)Errors

Fails when the query has no `order_by`, orders by an expression that isn’t a column or an alias, doesn’t select an ordered column, or has a `union`. Also fails when a fetched row holds NULL in an ordered column, when the query’s connection can’t be resolved, when the query fails, or when a row doesn’t map into `T`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#1012)

### impl\<P, N, J\> [ChildrenQuery](trait.ChildrenQuery.md)\<P\> for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#508)

### impl\<P, N, J\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#509)

#### `fn clone(&self) -> ManyToMany<P, N, J>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#521)

### impl\<P, N, J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#522)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#532)

### impl\<P, N, J\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#533)

#### `type Target = Builder<N>`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/many_to_many.rs#535)

#### `fn deref(&self) -> &Builder<N>`

Dereferences the value.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#865)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Factory](struct.Factory.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#877)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Many](struct.Many.md)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#883)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#889)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[[N]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#895)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#901)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#907)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#913)

### impl\<P, N, J\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &\[[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\]

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#919)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [[N; COUNT]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#925)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for \[[&amp;N](https://doc.rust-lang.org/nightly/std/primitive.reference.html); [COUNT](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#931)

### impl\<P, N, J, const COUNT: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for &[[N; COUNT]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#953)

### impl\<P, N, J, C\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for (C, [JoinValues](struct.JoinValues.md)\<J\>)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md), C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\>,

Related models with the same values for each of their join rows, through a relation with the join row `J`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#968)

### impl\<P, N, J, C, F\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\> for [(C, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>, C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N, J\>\>, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)) -\> \<J as JoinItem\<N\>\>::Values + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Related models with the values of each join row by the related model’s position.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/factory.rs#939)

### impl\<P, N, C\> [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N\>\> for (C, [Values](../db/struct.Values.md))

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), C: [IntoChildren](trait.IntoChildren.md)\<P, [ManyToMany](struct.ManyToMany.md)\<P, N\>\>,

Related models with the same values for each of their join rows, through a relation without a join row.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#365)

### impl\<P, N, J\> [RelationQuery](trait.RelationQuery.md) for [ManyToMany](struct.ManyToMany.md)\<P, N, J\>

where P: [Model](trait.Model.md), N: [Model](trait.Model.md), J: JoinItem\<N\>,

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#366)

#### `type Related = N`

The model that the query returns.
