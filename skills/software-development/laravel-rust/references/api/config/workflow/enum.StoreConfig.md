> Laravel Rust 0.1.4 · `laravel::config::workflow::StoreConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/workflow/enum.StoreConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#83)

[laravel](../../index.md)::[config](../index.md)::[workflow](index.md)

# Enum StoreConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#83)

``` rust
#[non_exhaustive]pub enum StoreConfig {
    Memory,
    Database(DatabaseStore),
    Custom(CustomStore),
}
```

Where a named store keeps workflow runs.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Memory"></a>

### Memory

Keeps runs in the application’s memory for as long as the application runs. Runs don’t survive a restart, so use it in tests and local experiments.

<a id="variant.Database"></a>

### Database([DatabaseStore](struct.DatabaseStore.md))

Keeps runs in database tables. The application creates the tables with the workflow tables’ schema.

<a id="variant.Custom"></a>

### Custom([CustomStore](struct.CustomStore.md))

Keeps runs with a driver that the application or a package registers by name. To learn more, read [`StoreConfig::custom`](#method.custom "associated function laravel::config::workflow::StoreConfig::custom").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#95)

### `impl StoreConfig`

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#105)

#### `pub fn custom(driver: impl Into<String>) -> CustomStore`

Returns a store that uses a driver registered with [`Drivers::extend`](../../workflow/struct.Drivers.md#method.extend).

``` rust
use laravel::config::workflow::{StoreConfig, Workflow};

let mut workflow = Workflow::default();
workflow.add_store("dynamodb", StoreConfig::custom("dynamodb"));
```

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#114)

#### `pub fn driver(&self) -> &str`

Returns the name of the driver that keeps the store’s runs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

### `impl Clone for StoreConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

#### `fn clone(&self) -> StoreConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

### `impl Debug for StoreConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

### `impl Eq for StoreConfig`

<a id="impl-From%3CCustomStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#161)

### `impl From<CustomStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#162)

#### `fn from(store: CustomStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-From%3CDatabaseStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#252)

### `impl From<DatabaseStore> for StoreConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#253)

#### `fn from(store: DatabaseStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

### `impl PartialEq for StoreConfig`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

#### `fn eq(&self, other: &StoreConfig) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#81)

### `impl StructuralPartialEq for StoreConfig`
