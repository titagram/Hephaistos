> Laravel Rust 0.1.4 · `laravel::search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/search.rs#1)

[laravel](../index.md)

# Module search 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/search.rs#1)

Full-text search over models, with the index kept in step with model writes.

Declare a model with `#[model(searchable)]`, mark the fields a search reads with `#[search]`, and implement [`Searchable`](trait.Searchable.md "trait laravel::search::Searchable"). `Post::search(terms)` then returns a [`Query`](struct.Query.md "struct laravel::search::Query"), which takes the same `filter`, `order_by`, `latest`, and `oldest` as a model query and returns models and paginators:

``` rust
use laravel::model::model;
use laravel::search::Searchable;
use laravel::time::Timestamp;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search(weight = 3)]
    pub title: String,
    #[search(full_text)]
    pub body: String,
    #[search(filterable)]
    pub published: bool,
    #[search(filterable, sortable)]
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

impl Searchable for Post {}

let posts = Post::search("rust").filter(Post::published.eq(true)).paginate(15).await?;
```

| Mark                    | The field is                                                                            |
|-------------------------|-----------------------------------------------------------------------------------------|
| `#[search]`             | Text that contains the terms                                                            |
| `#[search(prefix)]`     | Text that starts with the terms, such as an email                                       |
| `#[search(full_text)]`  | Long text with a full-text index, ranked by relevance on PostgreSQL, MySQL, and MariaDB |
| `#[search(weight = 3)]` | Text whose matches rank higher than other text’s                                        |
| `#[search(filterable)]` | A value that a search may filter on                                                     |
| `#[search(sortable)]`   | A value that a search may order by                                                      |

`SEARCH_ENGINE` chooses the engine, and `database`, the default, searches the model’s table. Laravel syncs a searchable model’s index after each `create!`, `update!`, `delete`, and `destroy` commits, inline or from a queued job with `SEARCH_QUEUE=true`. [`sync`](fn.sync.md "fn laravel::search::sync") syncs the rows of writes through a query, and [`without_syncing`](fn.without_syncing.md "fn laravel::search::without_syncing") skips syncing. The `search:import` and `search:flush` commands fill and empty a model’s index.

The [search guide](../../manual/search.md) covers each part.

A bare `#[search]` matches text, so a field of another type is a compile error that suggests `filter` or `sort`:

[ⓘ](index.md)

``` rust
#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search]
    pub published: bool,
}
```

A search doesn’t match the model’s key, so a text mark on the key is a compile error too:

[ⓘ](index.md)

``` rust
#[model(searchable)]
pub struct Post {
    #[search]
    pub id: i64,
    #[search]
    pub title: String,
}
```

So is a text mark on a search document’s field named after the key:

[ⓘ](index.md)

``` rust
#[model(searchable(document = PostDocument))]
pub struct Post {
    pub id: i64,
    pub title: String,
}

#[derive(search::Document)]
pub struct PostDocument {
    #[search]
    id: String,
    #[search]
    title: String,
}

impl From<&Post> for PostDocument {
    fn from(post: &Post) -> Self {
        Self {
            id: post.id.to_string(),
            title: post.title.clone(),
        }
    }
}
```

So is a mark on a model that isn’t `searchable`, or a mark the macro doesn’t know:

[ⓘ](index.md)

``` rust
#[model]
pub struct Post {
    pub id: i64,
    #[search(filterable)]
    pub published: bool,
}
```

[ⓘ](index.md)

``` rust
#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search(rank)]
    pub title: String,
}
```

A model declares its embeddings in `#[model(..)]` and keeps them in the table’s `embedding` column, which it doesn’t map, so an `embedding` mark is a compile error, and so is `embedding` without its dimensions:

[ⓘ](index.md)

``` rust
#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search]
    pub title: String,
    #[search(embedding, dimensions = 3)]
    pub embedding: Option<laravel::db::Vector>,
}
```

[ⓘ](index.md)

``` rust
#[model(searchable(embedding))]
pub struct Post {
    pub id: i64,
    #[search]
    pub title: String,
}
```

<a id="structs"></a>

## Structs

[Document](struct.Document.md)  
A model’s row as an index stores it: the key, and each marked field’s value by its column name. Times are Unix seconds, and UUIDs and ULIDs are text.

[Drivers](struct.Drivers.md)  
Search engine drivers, which `app.search()` returns while the application registers its services.

[EngineDefinition](struct.EngineDefinition.md)  
The configuration of the engine that a driver’s factory creates.

[Field](struct.Field.md)  
A field marked `#[search(..)]`, with the roles its marks give it.

[Filter](struct.Filter.md)  
A search’s filter on one field of its index, which an engine translates into its own syntax. A search keeps the documents that pass every one of its filters.

[Hits](struct.Hits.md)  
What an engine found: the keys in its order, how many documents match in all, and its whole response.

[Index](struct.Index.md)  
A searchable model’s index: its name, its key, and its marked fields, which every engine reads to build its settings.

[Query](struct.Query.md)  
A search of model `M`’s index, which `Post::search(terms)` starts.

[Search](struct.Search.md)  
What a search asks an engine: the terms, how to rank the matches, the filters, the orders, a window of results, and the engine’s own options.

[Sort](struct.Sort.md)  
A search’s order by a field marked `#[search(sortable)]`.

<a id="enums"></a>

## Enums

[Kind](enum.Kind.md)  
The type of a field’s values in the index.

[Operator](enum.Operator.md)  
The operator of a [`Filter`](struct.Filter.md "struct laravel::search::Filter").

[Ranking](enum.Ranking.md)  
How a search ranks its matches.

[Text](enum.Text.md)  
How a search matches a text field.

<a id="constants"></a>

## Constants

[EMBEDDING_COLUMN](constant.EMBEDDING_COLUMN.md)  
The column of an embedding model’s table, and the field of its documents, that holds each row’s embedding.

<a id="traits"></a>

## Traits

[Engine](trait.Engine.md)  
A search engine, which stores each index’s documents and answers searches with their keys.

[IntoSync](trait.IntoSync.md)  
The rows that [`sync`](fn.sync.md "fn laravel::search::sync") takes: a model, a list of models, or a model query.

[Searchable](trait.Searchable.md)  
A model whose rows a search can find, declared with `#[model(searchable)]`.

<a id="functions"></a>

## Functions

[sync](fn.sync.md)  
Make the index match the database for `rows`: a model, a list of models, or a model query.

[without_syncing](fn.without_syncing.md)  
Run `callback` without syncing model writes to their indexes, such as in a seeder that imports afterward, and return what it returns.

<a id="derives"></a>

## Derive Macros

[Document](derive.Document.md)  
Derive a search document’s fields from its `#[search(..)]` marks, for `#[model(searchable(document = PostDocument))]`.
