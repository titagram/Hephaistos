> Laravel Rust 0.1.4 · `laravel::feature::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#278)

[laravel](../index.md)::[feature](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#278)

``` rust
pub struct Drivers { /* private fields */ }
```

The registry of feature store drivers, from [`Registrar::features`](../container/struct.Registrar.md#method.features).

`FEATURE_STORE` selects a driver by name, and only the selected driver’s factory runs, when the application boots. A registration replaces an earlier one with the same name, including the built-in `memory` and `database` stores.

``` rust
use laravel::Application;

Application::configure().with_services(|app| {
    app.features().extend("local", |_app| async { Ok(LocalStore::default()) });
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#310)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#316)

#### `pub fn extend<S, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where S: [FeatureStore](trait.FeatureStore.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<S, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a store factory under a case-insensitive driver name.

The factory receives the container, with the final config and asynchronous service resolution. It runs once, when the application boots, and if it fails, the application doesn’t boot.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#302)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#303)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#282)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#283)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
