> Laravel Rust 0.1.4 · `laravel::search::Query` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Query.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#70)

[laravel](../index.md)::[search](index.md)

# Struct Query 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#70)

``` rust
pub struct Query<M>where
    M: Model,{ /* private fields */ }
```

A search of model `M`’s index, which `Post::search(terms)` starts.

Narrow it with [`filter`](#method.filter "method laravel::search::Query::filter"), order it with [`order_by`](#method.order_by "method laravel::search::Query::order_by"), and run it with [`get`](#method.get "method laravel::search::Query::get"), [`first`](#method.first "method laravel::search::Query::first"), [`keys`](#method.keys "method laravel::search::Query::keys"), [`paginate`](#method.paginate "method laravel::search::Query::paginate"), or [`simple_paginate`](#method.simple_paginate "method laravel::search::Query::simple_paginate"):

``` rust
let posts = Post::search("rust")
    .filter(Post::published.eq(true))
    .latest(Post::created_at)
    .limit(20)
    .get()
    .await?;
```

A search takes the conditions and orders of a model query, but an engine other than a database can’t run SQL. So a filter compares a field marked `#[search(filterable)]`, or the key, with a value through `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `is_in`, `is_not_in`, `is_null`, or `is_not_null`, one comparison per [`filter`](#method.filter "method laravel::search::Query::filter"). An order names a field marked `#[search(sortable)]`. Any other filter or order, such as one combined with `&`, `|`, or `!`, or a `between`, fails when the search runs, on every engine, with an error that names the mark or the condition to change.

Blank terms match every indexed row that passes the filters, in the order the search asks for.

[`semantic`](#method.semantic "method laravel::search::Query::semantic") and [`hybrid`](#method.hybrid "method laravel::search::Query::hybrid") rank the results by meaning instead, so a semantic or hybrid search with an order fails when it runs. So do [`min_similarity`](#method.min_similarity "method laravel::search::Query::min_similarity") on a text search and [`weights`](#method.weights "method laravel::search::Query::weights") on a search that isn’t hybrid.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Query%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#135)

### impl\<M\> [Query](struct.Query.md)\<M\>

where M: [Searchable](trait.Searchable.md),

<a id="method.order_by"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#155)

#### `pub fn order_by(self, order: impl Into<Order>) -> Query<M>`

Order the results by a field marked `#[search(sortable)]`, such as `Post::created_at.desc()`. Each call adds to the earlier orders.

Without an order, the most relevant results come first.

<a id="method.latest"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#161)

#### `pub fn latest(self, column: impl OrderColumn<M>) -> Query<M>`

Order the results by `column`, newest first.

<a id="method.oldest"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#166)

#### `pub fn oldest(self, column: impl OrderColumn<M>) -> Query<M>`

Order the results by `column`, oldest first.

<a id="method.semantic"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#195)

#### `pub const fn semantic(self) -> Query<M>`

Rank the results by meaning: by the similarity of each row’s embedding to the terms’ embedding, most similar first. A semantic search doesn’t match the text fields, so `"pasta recipes"` finds a post titled “How I make carbonara”:

``` rust
let posts = Post::search("pasta recipes").semantic().min_similarity(0.5).limit(10).get().await?;
```

The model needs `#[model(searchable(embedding(dimensions = N)))]`, and the application an embedder from `app.search().embed_with(..)`, or the engine its own embedding model. On the `database` engine, the results are the rows whose similarity is at least [`min_similarity`](#method.min_similarity "method laravel::search::Query::min_similarity"), 0.4 by default. Meilisearch and Typesense apply no cutoff without `min_similarity`, and Turbopuffer has none. Similarity is the order, so a search that already has an order fails when it runs.

<a id="method.hybrid"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#207)

#### `pub const fn hybrid(self) -> Query<M>`

Rank the results by both text and meaning, so the rows that both rankings place high come first, each ranking counting as [`weights`](#method.weights "method laravel::search::Query::weights") says. Each engine merges the two rankings its own way. The `database` engine merges the first 1,000 text matches and the first 1,000 semantic matches by each row’s rank in them, so it has at most 1,000 results.

It needs what [`semantic`](#method.semantic "method laravel::search::Query::semantic") needs.

<a id="method.min_similarity"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#217)

#### `pub const fn min_similarity(self, similarity: f64) -> Query<M>`

Keep the results of a semantic search, or the semantic matches of a hybrid one, whose cosine similarity to the terms is at least `similarity`, from 0 to 1. It’s 0.4 by default on the `database` engine. Meilisearch takes it as a ranking score threshold, and Typesense as a distance threshold of `1 - similarity`. Turbopuffer has no similarity cutoff, so a search there with `min_similarity` fails when it runs.

<a id="method.weights"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#225)

#### `pub const fn weights(self, text: f64, semantic: f64) -> Query<M>`

Set how much a hybrid search’s text ranking and semantic ranking count, each a positive number. Both count as 1 by default, so `weights(1.0, 2.0)` counts the semantic ranking twice as much.

<a id="method.filter"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#235)

#### `pub fn filter(self, condition: impl IntoCondition) -> Query<M>`

Keep the results that meet `condition`, a comparison of one field marked `#[search(filterable)]`, or the key, with `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `is_in`, `is_not_in`, `is_null`, or `is_not_null`. Each call adds to the earlier conditions with `and`. A `None` adds no condition. A condition combined with `&`, `|`, or `!`, or one that only SQL can run, fails when the search runs.

<a id="method.when"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#256)

#### `pub fn when( self, condition: bool, clauses: impl FnOnce(Query<M>) -> Query<M>, ) -> Query<M>`

Apply `clauses` when `condition` holds.

``` rust
let published_only = true;
let posts = Post::search("rust")
    .when(published_only, |search| search.filter(Post::published.eq(true)))
    .get()
    .await?;
```

<a id="method.when_some"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#276)

#### `pub fn when_some<V>( self, value: Option<V>, clauses: impl FnOnce(Query<M>, V) -> Query<M>, ) -> Query<M>`

Apply `clauses` when `value` is `Some`, passing them the value inside it.

``` rust
let category: Option<i64> = Some(3);
let posts = Post::search("rust")
    .when_some(category, |search, category| search.filter(Post::category_id.eq(category)))
    .get()
    .await?;
```

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#286)

#### `pub fn with(self, relations: impl IntoEager<M>) -> Query<M>`

Load `relations` into each result, as a model query’s `with` does. Pass one relation or a tuple of relations.

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#292)

#### `pub const fn limit(self, limit: u64) -> Query<M>`

Return at most `limit` results from [`get`](#method.get "method laravel::search::Query::get") and [`keys`](#method.keys "method laravel::search::Query::keys").

<a id="method.options"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#308)

#### `pub fn options(self, options: Value) -> Query<M>`

Merge `options` into the request that the engine sends, such as `json!({ "matchingStrategy": "all" })` for Meilisearch or `json!({ "num_typos": 0 })` for Typesense. An option replaces Laravel’s value of the same name, and each call adds to the earlier options.

The search fails on the `database` engine, which runs a query rather than sending a request.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `options` isn’t a JSON object.

<a id="method.raw"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#341)

#### `pub fn raw(&self) -> Pin<Box<dyn Future<Output = Result<Value, Error>> + Send>>`

Return the engine’s whole response to the search, as JSON, without loading models.

``` rust
let response = Post::search("pasta").raw().await?;

// On Meilisearch, the hits...
let hits = &response["hits"];
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails as [`get`](#method.get "method laravel::search::Query::get") does, and on the `database` engine, which runs a query rather than sending a request.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#363)

#### `pub fn get(&self) -> Pin<Box<dyn Future<Output = Result<Vec<M>, Error>> + Send>>`

Return the results, in the engine’s order.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the terms are blank, when a filter or an order breaks the rules above, when a semantic or hybrid search can’t run, or when the engine, the embedder, or the database fails.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#383)

#### `pub fn first( &self, ) -> Pin<Box<dyn Future<Output = Result<Option<M>, Error>> + Send>>`

Return the first result, or `None` when nothing matches.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails as [`get`](#method.get "method laravel::search::Query::get") does.

<a id="method.keys"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#394)

#### `pub fn keys( &self, ) -> Pin<Box<dyn Future<Output = Result<Vec<<M as Model>::Key>, Error>> + Send>>`

Return the keys of the results, in the engine’s order, without loading the models.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails as [`get`](#method.get "method laravel::search::Query::get") does.

<a id="method.paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#418)

#### `pub fn paginate(&self, per_page: u64) -> Paginate<Paginator<M>>`

Return the page of results that the request’s `page` query parameter asks for, with `per_page` results on each page and the total from the engine.

The page links keep the request’s whole query string, so page 2 of `?q=rust` keeps `q=rust`. The search ignores [`limit`](#method.limit "method laravel::search::Query::limit"). A hybrid search’s pages share its 1,000 results at most, so a page after them is empty.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Awaiting the page fails as [`get`](#method.get "method laravel::search::Query::get") does.

<a id="method.simple_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#458)

#### `pub fn simple_paginate(&self, per_page: u64) -> Paginate<SimplePaginator<M>>`

Return a page of results that knows only whether another page follows, as [`paginate`](#method.paginate "method laravel::search::Query::paginate") does, without counting every result.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Awaiting the page fails as [`get`](#method.get "method laravel::search::Query::get") does.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Query%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#102)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Query](struct.Query.md)\<M\>

where M: [Model](../model/trait.Model.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#103)

#### `fn clone(&self) -> Query<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Query%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#118)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Query](struct.Query.md)\<M\>

where M: [Model](../model/trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/query.rs#119)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
