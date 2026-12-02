> Laravel Rust 0.1.4 · `laravel::config::DriverSettings` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/struct.DriverSettings.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#21)

[laravel](../index.md)::[config](index.md)

# Struct DriverSettings 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#21)

``` rust
pub struct DriverSettings { /* private fields */ }
```

A custom driver’s settings, stored as a type that the driver defines.

Give a custom store, mailer, or queue connection its settings with its `settings` method, such as [`CustomStore::settings`](cache/struct.CustomStore.md#method.settings "method laravel::config::cache::CustomStore::settings"). The driver’s factory reads the settings back as their original type. Clones of a `DriverSettings` share the same settings.

Two `DriverSettings` are equal only when one is a clone of the other. Settings that merely hold equal values aren’t equal, because the settings’ type doesn’t have to implement `PartialEq`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DriverSettings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#20)

### `impl Clone for DriverSettings`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#20)

#### `fn clone(&self) -> DriverSettings`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DriverSettings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#70)

### `impl Debug for DriverSettings`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#71)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-DriverSettings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#82)

### `impl Eq for DriverSettings`

<a id="impl-PartialEq-for-DriverSettings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#76)

### `impl PartialEq for DriverSettings`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/driver_settings.rs#77)

#### `fn eq(&self, other: &DriverSettings) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)
