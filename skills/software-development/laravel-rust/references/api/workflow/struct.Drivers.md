> Laravel Rust 0.1.4 · `laravel::workflow::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#75)

[laravel](../index.md)::[workflow](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#75)

``` rust
pub struct Drivers { /* private fields */ }
```

Workflow store factories, configured before the application boots.

A store configured with [`StoreConfig::custom`](../config/workflow/enum.StoreConfig.md#method.custom "associated function laravel::config::workflow::StoreConfig::custom") names its driver, and the driver’s factory creates the store when a run first needs it. A later registration replaces an earlier one with the same name, including the built-in `database` and `memory` drivers.

``` rust
use laravel::Application;
use laravel::config::workflow::StoreConfig;

Application::configure()
    .with_config(|config, _| {
        config.workflow.add_store("dynamodb", StoreConfig::custom("dynamodb"));
        config.workflow.default = "dynamodb".into();
    })
    .with_services(|app| {
        app.workflow().extend("dynamodb", |_app, _definition| async { Ok(DynamoStore::default()) });
    });
```

The factory receives the store’s [`StoreDefinition`](struct.StoreDefinition.md "struct laravel::workflow::StoreDefinition"). You may give a store its own [settings](../config/workflow/struct.CustomStore.md#method.settings "method laravel::config::workflow::CustomStore::settings") and read them in the factory with [`StoreDefinition::settings`](struct.StoreDefinition.md#method.settings "method laravel::workflow::StoreDefinition::settings").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#87)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#95)

#### `pub fn extend<S, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where S: [Store](store/trait.Store.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md), [StoreDefinition](struct.StoreDefinition.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<S, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a store factory under a case-insensitive driver name.

The factory receives the container, with final configuration and asynchronous service resolution, and the definition of the store it creates. The factory runs in its own context when a run first needs the store, as a service’s factory does. If the factory fails or panics, the operation that needed the store fails, and the next operation calls the factory again.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#79)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#80)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#74)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#74)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
