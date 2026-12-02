> Laravel Rust 0.1.4 · `laravel::config::search::CustomEngine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/struct.CustomEngine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#461)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Struct CustomEngine 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#461)

``` rust
pub struct CustomEngine {
    pub driver: String,
    pub settings: Option<DriverSettings>,
}
```

An engine that a driver registered by name creates.

[`EngineConfig::custom`](enum.EngineConfig.md#method.custom "associated function laravel::config::search::EngineConfig::custom") returns one, and `SEARCH_ENGINE` set to the driver’s name chooses one without settings.

<a id="fields"></a>

## Fields

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The driver’s name, matched case-insensitively.

<a id="structfield.settings"></a>

[§](#structfield.settings)`settings: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>DriverSettings</code>](../struct.DriverSettings.md)`>`

The engine’s own settings, which the driver’s factory reads with [`EngineDefinition::settings`](../../search/struct.EngineDefinition.md#method.settings "method laravel::search::EngineDefinition::settings").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#469)

### `impl CustomEngine`

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#495)

#### `pub fn settings<T>(self, settings: T) -> CustomEngine`

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Gives the engine settings of a type that the driver defines.

``` rust
use laravel::config::search::{EngineConfig, Search};

#[derive(Debug)]
struct AlgoliaSettings {
    app_id: String,
}

let search = Search {
    engine: EngineConfig::custom("algolia")
        .settings(AlgoliaSettings { app_id: "ABC123".into() })
        .into(),
    ..Search::default()
};
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

### `impl Clone for CustomEngine`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

#### `fn clone(&self) -> CustomEngine`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

### `impl Debug for CustomEngine`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

### `impl Eq for CustomEngine`

<a id="impl-From%3CCustomEngine%3E-for-EngineConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#501)

### `impl From<CustomEngine> for EngineConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#502)

#### `fn from(engine: CustomEngine) -> EngineConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

### `impl PartialEq for CustomEngine`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

#### `fn eq(&self, other: &CustomEngine) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-CustomEngine"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#460)

### `impl StructuralPartialEq for CustomEngine`
