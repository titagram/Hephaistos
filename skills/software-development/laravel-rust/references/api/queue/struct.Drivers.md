> Laravel Rust 0.1.4 · `laravel::queue::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#405)

[laravel](../index.md)::[queue](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#405)

``` rust
pub struct Drivers { /* private fields */ }
```

Queue driver factories, configured before the application boots.

A connection configured with [`ConnectionConfig::custom`](../config/queue/enum.ConnectionConfig.md#method.custom "associated function laravel::config::queue::ConnectionConfig::custom") names its driver. The driver’s factory creates the connection’s driver the first time a job is pushed to the connection or a worker starts working it. A later registration replaces an earlier one with the same name, including the built-in `database`, `redis`, `sqs`, and `cloud` drivers.

``` rust
use laravel::Application;
use laravel::config::queue::ConnectionConfig;

Application::configure()
    .with_config(|config, _| {
        config.queue.add_connection("beanstalkd", ConnectionConfig::custom("beanstalkd"));
    })
    .with_services(|app| {
        app.queue().extend("beanstalkd", |_app, _definition| {
            BeanstalkdDriver::connect("127.0.0.1:11300")
        });
    });
```

The factory runs once for each connection that uses the driver, and receives that connection’s [`ConnectionDefinition`](struct.ConnectionDefinition.md "struct laravel::queue::ConnectionDefinition"). To use one driver differently in several connections, give each connection its own [settings](../config/queue/struct.CustomConnection.md#method.settings "method laravel::config::queue::CustomConnection::settings"), and read them in the factory with [`ConnectionDefinition::settings`](struct.ConnectionDefinition.md#method.settings "method laravel::queue::ConnectionDefinition::settings").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#417)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#426)

#### `pub fn extend<D, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where D: [Driver](trait.Driver.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md), [ConnectionDefinition](struct.ConnectionDefinition.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<D, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a driver factory under a case-insensitive name, and return `self` for more registrations.

The factory replaces any factory already registered under the name. It receives the container, with the final configuration and asynchronous service resolution, and the definition of the connection it creates a driver for. The factory runs in its own context, as a service’s factory does. If the factory fails or panics, the push or worker that needed the connection fails, and the next push or worker calls the factory again.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#409)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#410)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#404)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#404)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
