> Laravel Rust 0.1.4 · `laravel::workflow::StoreDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.StoreDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#134)

[laravel](../index.md)::[workflow](index.md)

# Struct StoreDefinition 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#134)

``` rust
pub struct StoreDefinition { /* private fields */ }
```

The name and configuration of the store that a driver’s factory creates.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#139)

### `impl StoreDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#149)

#### `pub fn name(&self) -> &str`

The store’s name, as configured.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#156)

#### `pub const fn config(&self) -> &StoreConfig`

The store’s configuration, such as a built-in driver’s settings after an application replaced that driver’s factory.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#167)

#### `pub fn settings<T>(&self) -> Result<&T, Error>`

where T: 'static,

The store’s own settings, set with [`CustomStore::settings`](../config/workflow/struct.CustomStore.md#method.settings "method laravel::config::workflow::CustomStore::settings"), as the driver’s own type.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the store has no settings, or if the settings are of another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#133)

### `impl Clone for StoreDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#133)

#### `fn clone(&self) -> StoreDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#133)

### `impl Debug for StoreDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/drivers.rs#133)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
