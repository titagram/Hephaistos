> Laravel Rust 0.1.4 · `laravel::search::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#258)

[laravel](../index.md)::[search](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#258)

``` rust
pub struct Drivers { /* private fields */ }
```

Search engine drivers, which `app.search()` returns while the application registers its services.

`SEARCH_ENGINE` set to another name than a built-in engine’s, or [`EngineConfig::custom`](../config/search/enum.EngineConfig.md#method.custom), chooses the driver of that name, and its factory creates the engine on the first search or sync:

``` rust
use laravel::Application;
use laravel::search::{Document, Engine, Hits, Index, Search};

#[derive(Debug)]
struct AlgoliaSettings {
    app_id: String,
}

struct Algolia {
    app_id: String,
}

impl Engine for Algolia {
    async fn upsert(&self, index: &Index, documents: &[Document]) -> laravel::Result<()> {
        // Send the documents to Algolia...
    }
    // The other methods...
}

Application::configure().with_services(|app| {
    app.search().extend("algolia", |_app, definition| async move {
        let settings = definition.settings::<AlgoliaSettings>()?;
        Ok(Algolia { app_id: settings.app_id.clone() })
    });
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#275)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#282)

#### `pub fn extend<E, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where E: [Engine](trait.Engine.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md), [EngineDefinition](struct.EngineDefinition.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<E, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register an engine factory under a case-insensitive driver name. A later registration of the same name replaces the earlier one.

The factory receives the container, which has the final configuration, and the [`EngineDefinition`](struct.EngineDefinition.md "struct laravel::search::EngineDefinition") with the engine’s settings. It runs once, on the application’s first search or sync. If it fails, that search or sync fails, and the next one calls it again.

<a id="method.embed_with"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#318)

#### `pub fn embed_with<F, Fut>(&mut self, embedder: F) -> &mut Drivers`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[Vector](../db/struct.Vector.md)\>, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register the embedder, which turns text into embeddings for semantic and hybrid searches. A later registration replaces the earlier one.

Laravel calls it with at most 100 texts at a time, in the application’s context, when it syncs a model that declares embeddings and when a semantic or hybrid search runs, except on the `discard` engine, which embeds nothing. It returns one embedding for each text, in order, each with the dimensions of the model’s `#[model(searchable(embedding(dimensions = N)))]`:

``` rust
use laravel::Application;
use laravel::db::Vector;

Application::configure().with_services(|app| {
    app.search().embed_with(|texts: Vec<String>| async move {
        // Ask your embedding provider for one embedding of each text...
        Ok(texts.iter().map(|_| Vector::from(vec![0.0; 1536])).collect())
    });
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#263)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#264)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#257)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#257)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
