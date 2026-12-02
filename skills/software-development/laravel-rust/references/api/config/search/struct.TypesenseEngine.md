> Laravel Rust 0.1.4 · `laravel::config::search::TypesenseEngine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/struct.TypesenseEngine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#351)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Struct TypesenseEngine 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#351)

``` rust
pub struct TypesenseEngine {
    pub host: String,
    pub port: u16,
    pub protocol: String,
    pub api_key: Option<String>,
    pub embedding_model: Option<String>,
}
```

A Typesense server, read from `TYPESENSE_HOST`, `TYPESENSE_PORT`, `TYPESENSE_PROTOCOL`, `TYPESENSE_API_KEY`, and `TYPESENSE_EMBEDDING_MODEL`.

<a id="fields"></a>

## Fields

<a id="structfield.host"></a>

[§](#structfield.host)`host: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The server’s host. The default is `localhost`.

<a id="structfield.port"></a>

[§](#structfield.port)`port: `[<code>u16</code>](https://doc.rust-lang.org/nightly/std/primitive.u16.html)

The server’s port. The default is `8108`.

<a id="structfield.protocol"></a>

[§](#structfield.protocol)`protocol: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

`http` or `https`. The default is `http`.

<a id="structfield.api_key"></a>

[§](#structfield.api_key)`api_key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The API key, which Typesense requires.

<a id="structfield.embedding_model"></a>

[§](#structfield.embedding_model)`embedding_model: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

A model that Typesense embeds the text fields and the terms of semantic and hybrid searches with, such as `ts/all-MiniLM-L12-v2`, for models that declare no embeddings. The collection then has an `embedding` field that Typesense fills.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#366)

### `impl TypesenseEngine`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#370)

#### `pub fn from_env(env: &Env) -> TypesenseEngine`

Read `TYPESENSE_HOST`, `TYPESENSE_PORT`, `TYPESENSE_PROTOCOL`, `TYPESENSE_API_KEY`, and `TYPESENSE_EMBEDDING_MODEL`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#384)

#### `pub fn url(&self) -> String`

The server’s URL, such as `http://localhost:8108`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

### `impl Clone for TypesenseEngine`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

#### `fn clone(&self) -> TypesenseEngine`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#389)

### `impl Debug for TypesenseEngine`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#390)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

### `impl Eq for TypesenseEngine`

<a id="impl-PartialEq-for-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

### `impl PartialEq for TypesenseEngine`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

#### `fn eq(&self, other: &TypesenseEngine) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-TypesenseEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#350)

### `impl StructuralPartialEq for TypesenseEngine`
