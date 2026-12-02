> Laravel Rust 0.1.4 · `laravel::config::search::MeilisearchEmbedder` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/enum.MeilisearchEmbedder.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#236)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Enum MeilisearchEmbedder 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#236)

``` rust
pub enum MeilisearchEmbedder {
    HuggingFace {
        model: String,
    },
    OpenAi {
        model: String,
        api_key: String,
    },
    Named(String),
}
```

The embedder that Meilisearch embeds documents and search terms with, for models that declare no embeddings.

`search:index` sets up a Hugging Face or OpenAI embedder named `laravel` in each such model’s index, whose document template joins the model’s text fields with blank lines. Meilisearch embeds at most the first 400 bytes of that text, and embeds every document again when the embedder’s source, model, or template changes. A [`Named`](#variant.Named "variant laravel::config::search::MeilisearchEmbedder::Named") embedder is one the application set up in each index’s settings itself, which Laravel leaves as it is.

| Variant       | Variables                                                                                                 |
|---------------|-----------------------------------------------------------------------------------------------------------|
| `HuggingFace` | `MEILISEARCH_EMBEDDING_SOURCE=huggingFace` and `MEILISEARCH_EMBEDDING_MODEL`                              |
| `OpenAi`      | `MEILISEARCH_EMBEDDING_SOURCE=openAi`, `MEILISEARCH_EMBEDDING_MODEL`, and `MEILISEARCH_EMBEDDING_API_KEY` |
| `Named`       | `MEILISEARCH_EMBEDDER`                                                                                    |

``` rust
use laravel::config::Env;
use laravel::config::search::{MeilisearchEmbedder, MeilisearchEngine};

let env = Env::from_iter([
    ("MEILISEARCH_EMBEDDING_SOURCE", "huggingFace"),
    ("MEILISEARCH_EMBEDDING_MODEL", "BAAI/bge-small-en-v1.5"),
]);
assert_eq!(
    MeilisearchEngine::from_env(&env).embedder,
    Some(MeilisearchEmbedder::HuggingFace {
        model: "BAAI/bge-small-en-v1.5".into()
    })
);
```

Setting both `MEILISEARCH_EMBEDDER` and `MEILISEARCH_EMBEDDING_SOURCE`, a source other than `huggingFace` and `openAi`, a source without a model, or `openAi` without an API key stops the application from starting.

<a id="variants"></a>

## Variants

<a id="variant.HuggingFace"></a>

### HuggingFace

A [Hugging Face](https://huggingface.co/models) model that Meilisearch runs itself, such as `BAAI/bge-small-en-v1.5`.

<a id="variant.HuggingFace.fields"></a>

#### Fields

<a id="variant.HuggingFace.field.model"></a>

[§](#variant.HuggingFace.field.model)`model: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The model’s name.

<a id="variant.OpenAi"></a>

### OpenAi

An [OpenAI](https://platform.openai.com/docs/guides/embeddings) embedding model, such as `text-embedding-3-small`, which Meilisearch calls with the API key.

<a id="variant.OpenAi.fields"></a>

#### Fields

<a id="variant.OpenAi.field.model"></a>

[§](#variant.OpenAi.field.model)`model: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The model’s name.

<a id="variant.OpenAi.field.api_key"></a>

[§](#variant.OpenAi.field.api_key)`api_key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The OpenAI API key that Meilisearch embeds with.

<a id="variant.Named"></a>

### Named([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

An embedder that the application set up in each index’s settings, by its name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MeilisearchEmbedder"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

### `impl Clone for MeilisearchEmbedder`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

#### `fn clone(&self) -> MeilisearchEmbedder`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MeilisearchEmbedder"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#315)

### `impl Debug for MeilisearchEmbedder`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#316)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-MeilisearchEmbedder"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

### `impl Eq for MeilisearchEmbedder`

<a id="impl-PartialEq-for-MeilisearchEmbedder"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

### `impl PartialEq for MeilisearchEmbedder`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

#### `fn eq(&self, other: &MeilisearchEmbedder) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-MeilisearchEmbedder"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#235)

### `impl StructuralPartialEq for MeilisearchEmbedder`
