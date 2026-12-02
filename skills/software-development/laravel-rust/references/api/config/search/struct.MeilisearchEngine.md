> Laravel Rust 0.1.4 · `laravel::config::search::MeilisearchEngine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/struct.MeilisearchEngine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#166)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Struct MeilisearchEngine 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#166)

``` rust
pub struct MeilisearchEngine {
    pub host: String,
    pub key: Option<String>,
    pub embedder: Option<MeilisearchEmbedder>,
}
```

A Meilisearch server, read from `MEILISEARCH_HOST`, `MEILISEARCH_KEY`, and the embedder’s variables, as [`MeilisearchEmbedder`](enum.MeilisearchEmbedder.md "enum laravel::config::search::MeilisearchEmbedder") describes.

<a id="fields"></a>

## Fields

<a id="structfield.host"></a>

[§](#structfield.host)`host: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The server’s URL, such as `http://127.0.0.1:7700`. The default is `http://localhost:7700`.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The API key, sent as a bearer token, or `None` for a server without a master key.

<a id="structfield.embedder"></a>

[§](#structfield.embedder)`embedder: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>MeilisearchEmbedder</code>](enum.MeilisearchEmbedder.md)`>`

The embedder that embeds the documents and the terms of semantic and hybrid searches, for models that declare no embeddings, or `None` for none.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#176)

### `impl MeilisearchEngine`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#179)

#### `pub fn from_env(env: &Env) -> MeilisearchEngine`

Read `MEILISEARCH_HOST`, `MEILISEARCH_KEY`, and the embedder’s variables.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

### `impl Clone for MeilisearchEngine`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

#### `fn clone(&self) -> MeilisearchEngine`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#190)

### `impl Debug for MeilisearchEngine`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#191)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

### `impl Eq for MeilisearchEngine`

<a id="impl-PartialEq-for-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

### `impl PartialEq for MeilisearchEngine`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

#### `fn eq(&self, other: &MeilisearchEngine) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-MeilisearchEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#165)

### `impl StructuralPartialEq for MeilisearchEngine`
