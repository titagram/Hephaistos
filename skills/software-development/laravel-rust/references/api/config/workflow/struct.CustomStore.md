> Laravel Rust 0.1.4 · `laravel::config::workflow::CustomStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/workflow/struct.CustomStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#127)

[laravel](../../index.md)::[config](../index.md)::[workflow](index.md)

# Struct CustomStore 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#127)

``` rust
pub struct CustomStore {
    pub driver: String,
    pub settings: Option<DriverSettings>,
}
```

A store that uses a driver the application or a package registers by name.

[`StoreConfig::custom`](enum.StoreConfig.md#method.custom "associated function laravel::config::workflow::StoreConfig::custom") returns one.

<a id="fields"></a>

## Fields

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The driver’s name, matched case-insensitively.

<a id="structfield.settings"></a>

[§](#structfield.settings)`settings: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>DriverSettings</code>](../struct.DriverSettings.md)`>`

The store’s own settings, which the driver’s factory reads with [`StoreDefinition::settings`](../../workflow/struct.StoreDefinition.md#method.settings).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#135)

### `impl CustomStore`

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#155)

#### `pub fn settings<T>(self, settings: T) -> CustomStore`

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Gives the store settings of a type that the driver defines.

``` rust
use laravel::config::workflow::{StoreConfig, Workflow};

#[derive(Debug)]
struct DynamoDbSettings {
    table: String,
}

let mut workflow = Workflow::default();
workflow.add_store(
    "dynamodb",
    StoreConfig::custom("dynamodb").settings(DynamoDbSettings {
        table: "workflows".into(),
    }),
);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

### `impl Clone for CustomStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

#### `fn clone(&self) -> CustomStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

### `impl Debug for CustomStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

### `impl Eq for CustomStore`

<a id="impl-From%3CCustomStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#161)

### `impl From<CustomStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#162)

#### `fn from(store: CustomStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

### `impl PartialEq for CustomStore`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

#### `fn eq(&self, other: &CustomStore) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-CustomStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#126)

### `impl StructuralPartialEq for CustomStore`
