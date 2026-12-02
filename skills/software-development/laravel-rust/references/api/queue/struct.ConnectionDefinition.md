> Laravel Rust 0.1.4 · `laravel::queue::ConnectionDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.ConnectionDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#462)

[laravel](../index.md)::[queue](index.md)

# Struct ConnectionDefinition 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#462)

``` rust
pub struct ConnectionDefinition { /* private fields */ }
```

The name and configuration of the connection that a driver’s factory creates a driver for.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConnectionDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#467)

### `impl ConnectionDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#477)

#### `pub fn name(&self) -> &str`

The connection’s name, as configured.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#484)

#### `pub const fn config(&self) -> &ConnectionConfig`

The connection’s configuration, such as a built-in driver’s settings when an application replaced that driver’s factory.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#495)

#### `pub fn settings<T>(&self) -> Result<&T, Error>`

where T: 'static,

The connection’s own settings, as the driver’s own type.

The settings are the value given with [`CustomConnection::settings`](../config/queue/struct.CustomConnection.md#method.settings "method laravel::config::queue::CustomConnection::settings").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the connection has no settings, or when the settings are of another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#461)

### `impl Clone for ConnectionDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#461)

#### `fn clone(&self) -> ConnectionDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#461)

### `impl Debug for ConnectionDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#461)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
