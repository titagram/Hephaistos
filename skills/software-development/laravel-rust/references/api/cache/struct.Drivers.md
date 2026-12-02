> Laravel Rust 0.1.4 · `laravel::cache::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#54)

[laravel](../index.md)::[cache](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#54)

``` rust
pub struct Drivers { /* private fields */ }
```

Cache driver factories, configured before the application boots.

A store configured with [`StoreConfig::custom`](../config/cache/enum.StoreConfig.md#method.custom "associated function laravel::config::cache::StoreConfig::custom") names its driver, and the driver’s factory creates the store when it’s first used. Later registrations replace earlier ones, including the built-in `memory`, `database`, `redis`, `discard`, and `failover` drivers.

``` rust
use laravel::Application;
use laravel::cache::MemoryStore;
use laravel::config::cache::StoreConfig;

Application::configure()
    .with_config(|config, _| {
        config.cache.add_store("shared", StoreConfig::custom("shared"));
    })
    .with_services(|app| {
        app.singleton(|_| async { Ok(MemoryStore::default()) });
        app.cache().extend("shared", |app, _definition| async move {
            app.resolve::<MemoryStore>().await
        });
    });
```

The factory runs once for each store that uses the driver, and receives that store’s [`StoreDefinition`](struct.StoreDefinition.md "struct laravel::cache::StoreDefinition"). To use one driver differently in several stores, give each store its own [settings](../config/cache/struct.CustomStore.md#method.settings "method laravel::config::cache::CustomStore::settings"), and read them in the factory with [`StoreDefinition::settings`](struct.StoreDefinition.md#method.settings "method laravel::cache::StoreDefinition::settings").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#66)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#79)

#### `pub fn extend<S, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where S: [Store](trait.Store.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md), [StoreDefinition](struct.StoreDefinition.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<S, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a store factory under a case-insensitive driver name.

The factory receives the container, which has the final configuration and resolves services asynchronously. It also receives the definition of the store it creates. The factory runs on the store’s first cache operation, in a context of its own, as a service’s factory does. If the factory fails or panics, that operation fails, and the next operation calls the factory again.

A factory that resolves a service whose own factory uses the store fails with a “depends on itself” error. The application’s `with_services` callbacks run after every provider’s `register`, so a driver that a callback registers replaces a provider’s driver of the same name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#58)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#59)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#53)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#53)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
