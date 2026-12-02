> Laravel Rust 0.1.4 · `laravel::search::Engine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/trait.Engine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#37)

[laravel](../index.md)::[search](index.md)

# Trait Engine 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#37)

``` rust
pub trait Engine:
    Send
    + Sync
    + 'static {
    // Required methods
    fn upsert(
        &self,
        index: &Index,
        documents: &[Document],
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn delete(
        &self,
        index: &Index,
        keys: &[Value],
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn search(
        &self,
        index: &Index,
        search: &Search,
    ) -> impl Future<Output = Result<Hits, Error>> + Send;
    fn flush(
        &self,
        index: &Index,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn sync_index(
        &self,
        index: &Index,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn delete_index(
        &self,
        name: &str,
    ) -> impl Future<Output = Result<bool, Error>> + Send;
}
```

A search engine, which stores each index’s documents and answers searches with their keys.

Implement it to add an engine, and register it by name with `app.search().extend(..)`. Every method receives the [`Index`](struct.Index.md "struct laravel::search::Index"), which names the index and lists its fields with their roles, so an engine builds its settings and its requests from the marks.

The framework checks each search’s filters and orders before the engine sees them, so a [`Filter`](struct.Filter.md "struct laravel::search::Filter") names only the key and fields marked `#[search(filterable)]`, and a [`Sort`](struct.Sort.md "struct laravel::search::Sort") only fields marked `#[search(sortable)]`. An engine that can’t run one fails with an error that says why.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.upsert"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#40)

#### `fn upsert( &self, index: &Index, documents: &[Document], ) -> impl Future<Output = Result<(), Error>> + Send`

Add `documents` to the index, replacing the documents with the same keys. An engine that creates its indexes on demand creates the index first.

<a id="tymethod.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#44)

#### `fn delete( &self, index: &Index, keys: &[Value], ) -> impl Future<Output = Result<(), Error>> + Send`

Remove the documents with `keys` from the index. Keys that the index doesn’t hold, and an index that doesn’t exist, aren’t errors.

<a id="tymethod.search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#47)

#### `fn search( &self, index: &Index, search: &Search, ) -> impl Future<Output = Result<Hits, Error>> + Send`

Return the keys of the documents that match `search`, in the engine’s order.

<a id="tymethod.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#50)

#### `fn flush(&self, index: &Index) -> impl Future<Output = Result<(), Error>> + Send`

Remove every document from the index. A missing index isn’t an error.

<a id="tymethod.sync_index"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#55)

#### `fn sync_index( &self, index: &Index, ) -> impl Future<Output = Result<(), Error>> + Send`

Create the index when it’s missing, and send the settings its fields derive, as `search:index` does for each searchable model. Running it again leaves the index as it is, so a deploy may run it every time.

<a id="tymethod.delete_index"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#59)

#### `fn delete_index( &self, name: &str, ) -> impl Future<Output = Result<bool, Error>> + Send`

Delete the index named `name` with its documents and settings, returning whether it existed. A missing index isn’t an error.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
