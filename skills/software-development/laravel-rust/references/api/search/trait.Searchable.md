> Laravel Rust 0.1.4 · `laravel::search::Searchable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/trait.Searchable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#53)

[laravel](../index.md)::[search](index.md)

# Trait Searchable 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#53)

``` rust
pub trait Searchable: Model + __Declared {
    // Provided methods
    fn indexed(query: Builder<Self>) -> Builder<Self> { ... }
    fn needs_reindex(&self, changes: &Changes<Self>) -> bool { ... }
    fn embedding_input(&self) -> Option<String> { ... }
}
```

A model whose rows a search can find, declared with `#[model(searchable)]`.

Every method has a default, so the implementation may be empty:

``` rust
use laravel::model::model;
use laravel::search::Searchable;

#[model(searchable)]
pub struct Post {
    pub id: i64,
    #[search]
    pub title: String,
    #[search(filterable)]
    pub published: bool,
}

impl Searchable for Post {}
```

<a id="provided-methods"></a>

## Provided Methods

<a id="method.indexed"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#63)

#### `fn indexed(query: Builder<Self>) -> Builder<Self>`

Narrow the query that decides which rows the index holds.

Syncing and importing read rows through this query, and a search on the `database` engine starts from it. The index holds exactly the rows it returns, so a row that stops matching, such as a post that’s unpublished, leaves the index when it syncs. The default returns the query unchanged, so the index holds every row.

The query may also eager-load relations with `with`, which every search’s results then hold.

<a id="method.needs_reindex"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#74)

#### `fn needs_reindex(&self, changes: &Changes<Self>) -> bool`

Whether an update with `changes` should sync the model.

The default syncs when the update changes the key or a field marked `#[search(..)]`. A model whose [`indexed`](#method.indexed "associated function laravel::search::Searchable::indexed") filters its rows, that has a search document, or whose [`embedding_input`](#method.embedding_input "method laravel::search::Searchable::embedding_input") returns `Some`, syncs on every update, because Laravel can’t tell which columns those read. An override decides on its own.

<a id="method.embedding_input"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#118)

#### `fn embedding_input(&self) -> Option<String>`

The text that a sync embeds for this row, for a model that declares `#[model(searchable(embedding(dimensions = N)))]`.

The default, `None`, embeds the fields that a search matches as text, joined with blank lines and skipping blank ones. Return `Some` to embed other text:

``` rust
impl Searchable for Recipe {
    fn embedding_input(&self) -> Option<String> {
        Some(format!("{}\n\nIngredients: {}", self.title, self.ingredients))
    }
}
```

Blank text stores no embedding, so a semantic search doesn’t find the row on the `database` engine. Laravel can’t tell which columns your text reads, so a row whose `embedding_input` returns `Some` syncs on every update, unless [`needs_reindex`](#method.needs_reindex "method laravel::search::Searchable::needs_reindex") is overridden.

Laravel calls it only for a model that declares embeddings. A model without them ignores it, including when a search engine embeds its documents with its own model.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
