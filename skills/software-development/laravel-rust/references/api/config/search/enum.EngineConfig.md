> Laravel Rust 0.1.4 · `laravel::config::search::EngineConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/enum.EngineConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#110)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Enum EngineConfig 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#110)

``` rust
#[non_exhaustive]pub enum EngineConfig {
    Database,
    Meilisearch(MeilisearchEngine),
    Typesense(TypesenseEngine),
    Turbopuffer(TurbopufferEngine),
    Discard,
    Custom(CustomEngine),
}
```

The engine that holds a search index, and its settings.

`SEARCH_ENGINE` chooses the variant by name. Any other name chooses a [custom engine](struct.CustomEngine.md "struct laravel::config::search::CustomEngine") of that name, which a package registers with `app.search().extend(..)`.

``` rust
use laravel::config::Env;
use laravel::config::search::EngineConfig;

let env = Env::from_iter([("SEARCH_ENGINE", "meilisearch"), ("MEILISEARCH_HOST", "http://search:7700")]);
let EngineConfig::Meilisearch(meilisearch) = EngineConfig::from_env(&env) else {
    unreachable!()
};
assert_eq!(meilisearch.host, "http://search:7700");
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Database"></a>

### Database

Searches the model’s table with SQL, so it needs no other service and no index to sync.

<a id="variant.Meilisearch"></a>

### Meilisearch([MeilisearchEngine](struct.MeilisearchEngine.md))

A [Meilisearch](https://www.meilisearch.com) server.

<a id="variant.Typesense"></a>

### Typesense([TypesenseEngine](struct.TypesenseEngine.md))

A [Typesense](https://typesense.org) server.

<a id="variant.Turbopuffer"></a>

### Turbopuffer([TurbopufferEngine](struct.TurbopufferEngine.md))

[Turbopuffer](https://turbopuffer.com).

<a id="variant.Discard"></a>

### Discard

Keeps nothing and finds nothing, for environments that shouldn’t reach a search service.

<a id="variant.Custom"></a>

### Custom([CustomEngine](struct.CustomEngine.md))

An engine that the application or a package registers by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#126)

### `impl EngineConfig`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#129)

#### `pub fn from_env(env: &Env) -> EngineConfig`

Read the engine named by `SEARCH_ENGINE`, case-insensitively, with its own variables.

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#145)

#### `pub fn custom(driver: impl Into<String>) -> CustomEngine`

A custom engine whose driver is registered under `driver`.

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#151)

#### `pub fn driver(&self) -> &str`

The engine’s driver name, such as `meilisearch`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl Clone for EngineConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

#### `fn clone(&self) -> EngineConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl Debug for EngineConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl Default for EngineConfig`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

#### `fn default() -> EngineConfig`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl Eq for EngineConfig`

<a id="impl-From%3CCustomEngine%3E-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#501)

### `impl From<CustomEngine> for EngineConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#502)

#### `fn from(engine: CustomEngine) -> EngineConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl PartialEq for EngineConfig`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

#### `fn eq(&self, other: &EngineConfig) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#108)

### `impl StructuralPartialEq for EngineConfig`
