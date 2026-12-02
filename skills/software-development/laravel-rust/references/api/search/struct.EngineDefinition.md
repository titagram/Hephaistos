> Laravel Rust 0.1.4 · `laravel::search::EngineDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.EngineDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#405)

[laravel](../index.md)::[search](index.md)

# Struct EngineDefinition 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#405)

``` rust
pub struct EngineDefinition { /* private fields */ }
```

The configuration of the engine that a driver’s factory creates.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EngineDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#409)

### `impl EngineDefinition`

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#412)

#### `pub const fn config(&self) -> &EngineConfig`

The engine’s configuration, such as a built-in engine’s settings.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#423)

#### `pub fn settings<T>(&self) -> Result<&T, Error>`

where T: 'static,

The engine’s own settings, given with [`CustomEngine::settings`](../config/search/struct.CustomEngine.md#method.settings), as the driver’s own type.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the engine wasn’t given settings, or when they have another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-EngineDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#404)

### `impl Clone for EngineDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#404)

#### `fn clone(&self) -> EngineDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-EngineDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#404)

### `impl Debug for EngineDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#404)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
