> Laravel Rust 0.1.4 · `laravel::config::search::TurbopufferEngine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/struct.TurbopufferEngine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#405)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Struct TurbopufferEngine 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#405)

``` rust
pub struct TurbopufferEngine {
    pub api_key: Option<String>,
    pub region: String,
    pub base_url: Option<String>,
    pub embedding_model: Option<String>,
}
```

Turbopuffer, read from `TURBOPUFFER_API_KEY`, `TURBOPUFFER_REGION`, `TURBOPUFFER_BASE_URL`, and `TURBOPUFFER_EMBEDDING_MODEL`.

<a id="fields"></a>

## Fields

<a id="structfield.api_key"></a>

[§](#structfield.api_key)`api_key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The API key, which Turbopuffer requires.

<a id="structfield.region"></a>

[§](#structfield.region)`region: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The region, such as `gcp-us-central1`, the default.

<a id="structfield.base_url"></a>

[§](#structfield.base_url)`base_url: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The API’s URL, or `None` for the region’s, `https://{region}.turbopuffer.com`.

<a id="structfield.embedding_model"></a>

[§](#structfield.embedding_model)`embedding_model: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

A model that Turbopuffer embeds the text fields and the terms of semantic and hybrid searches with, for models that declare no embeddings. The namespace then has an `embedding_input` attribute that Turbopuffer embeds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#418)

### `impl TurbopufferEngine`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#422)

#### `pub fn from_env(env: &Env) -> TurbopufferEngine`

Read `TURBOPUFFER_API_KEY`, `TURBOPUFFER_REGION`, `TURBOPUFFER_BASE_URL`, and `TURBOPUFFER_EMBEDDING_MODEL`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#437)

#### `pub fn url(&self) -> String`

The API’s URL.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

### `impl Clone for TurbopufferEngine`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

#### `fn clone(&self) -> TurbopufferEngine`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#444)

### `impl Debug for TurbopufferEngine`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#445)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

### `impl Eq for TurbopufferEngine`

<a id="impl-PartialEq-for-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

### `impl PartialEq for TurbopufferEngine`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

#### `fn eq(&self, other: &TurbopufferEngine) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TurbopufferEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#404)

### `impl StructuralPartialEq for TurbopufferEngine`
