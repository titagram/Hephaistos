> Laravel Rust 0.1.4 · `laravel::search::sync` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/fn.sync.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#116)

[laravel](../index.md)::[search](index.md)

# Function sync 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/sync.rs#116)

``` rust
pub async fn sync<M>(rows: impl IntoSync<M>) -> Result<(), Error>where
    M: Searchable,
```

Make the index match the database for `rows`: a model, a list of models, or a model query.

Writes through a query, `insert`, and `upsert` dispatch no model events, so sync their rows yourself. The sync reads each row through the model’s `indexed` query, indexes the rows it finds, and removes the others. With `SEARCH_QUEUE=true`, it dispatches a job for each 500 rows instead.

On the `database` engine the index is the table, so there’s nothing to sync, except a model’s embeddings: a model that declares `#[model(searchable(embedding(dimensions = N)))]` embeds the rows on every engine.

``` rust
use laravel::search;

Post::query().filter(Post::user_id.eq(7)).update().published(false).await?;

search::sync(Post::query().filter(Post::user_id.eq(7))).await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails when the query fails, when the engine fails, or when a job can’t be dispatched.
