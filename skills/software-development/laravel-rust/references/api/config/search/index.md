> Laravel Rust 0.1.4 · `laravel::config::search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#4)

[laravel](../../index.md)::[config](../index.md)

# Module search 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/mod.rs#4)

The `search` configuration section, which chooses the search engine and how the index syncs.

<a id="structs"></a>

## Structs

[CustomEngine](struct.CustomEngine.md)  
An engine that a driver registered by name creates.

[MeilisearchEngine](struct.MeilisearchEngine.md)  
A Meilisearch server, read from `MEILISEARCH_HOST`, `MEILISEARCH_KEY`, and the embedder’s variables, as [`MeilisearchEmbedder`](enum.MeilisearchEmbedder.md "enum laravel::config::search::MeilisearchEmbedder") describes.

[Search](struct.Search.md)  
The search engine, the prefix of its index names, and how model writes reach the index.

[TurbopufferEngine](struct.TurbopufferEngine.md)  
Turbopuffer, read from `TURBOPUFFER_API_KEY`, `TURBOPUFFER_REGION`, `TURBOPUFFER_BASE_URL`, and `TURBOPUFFER_EMBEDDING_MODEL`.

[TypesenseEngine](struct.TypesenseEngine.md)  
A Typesense server, read from `TYPESENSE_HOST`, `TYPESENSE_PORT`, `TYPESENSE_PROTOCOL`, `TYPESENSE_API_KEY`, and `TYPESENSE_EMBEDDING_MODEL`.

<a id="enums"></a>

## Enums

[EngineConfig](enum.EngineConfig.md)  
The engine that holds a search index, and its settings.

[MeilisearchEmbedder](enum.MeilisearchEmbedder.md)  
The embedder that Meilisearch embeds documents and search terms with, for models that declare no embeddings.
