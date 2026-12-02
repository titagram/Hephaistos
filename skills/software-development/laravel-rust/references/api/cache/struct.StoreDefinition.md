> Laravel Rust 0.1.4 · `laravel::cache::StoreDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.StoreDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#151)

[laravel](../index.md)::[cache](index.md)

# Struct StoreDefinition 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#151)

``` rust
pub struct StoreDefinition { /* private fields */ }
```

The name and configuration of the store that a driver’s factory creates.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#156)

### `impl StoreDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#166)

#### `pub fn name(&self) -> &str`

The store’s name, as configured.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#173)

#### `pub const fn config(&self) -> &StoreConfig`

The store’s configuration, such as a built-in driver’s settings when its factory was replaced.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#183)

#### `pub fn settings<T>(&self) -> Result<&T, Error>`

where T: 'static,

The store’s own settings, given with [`CustomStore::settings`](../config/cache/struct.CustomStore.md#method.settings "method laravel::config::cache::CustomStore::settings"), as the driver’s own type.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the store wasn’t given settings, or when the settings have another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#150)

### `impl Clone for StoreDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#150)

#### `fn clone(&self) -> StoreDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StoreDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#150)

### `impl Debug for StoreDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/drivers.rs#150)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
