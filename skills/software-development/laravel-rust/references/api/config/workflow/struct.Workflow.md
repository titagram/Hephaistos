> Laravel Rust 0.1.4 · `laravel::config::workflow::Workflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/workflow/struct.Workflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#34)

[laravel](../../index.md)::[config](../index.md)::[workflow](index.md)

# Struct Workflow 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#34)

``` rust
pub struct Workflow {
    pub default: String,
    pub stores: BTreeMap<String, StoreConfig>,
}
```

The named workflow stores, each using a built-in or registered driver.

| Field     | Variable         | Default                 |
|-----------|------------------|-------------------------|
| `default` | `WORKFLOW_STORE` | `database`              |
| `stores`  |                  | `database` and `memory` |

The `database` store reads `DB_WORKFLOW_CONNECTION`. Reading the configuration doesn’t open any store.

When `default` doesn’t name a configured store, the application doesn’t start.

``` rust
use laravel::config::workflow::{DatabaseStore, Workflow};
use laravel::config::{self, Env};

#[config::section]
fn workflow(env: &Env) -> Workflow {
    let mut workflow = Workflow::from_env(env);

    workflow.add_store("database", DatabaseStore::new().connection("workflows"));

    workflow
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the store that keeps every run.

<a id="structfield.stores"></a>

[§](#structfield.stores)`stores: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>StoreConfig</code>](enum.StoreConfig.md)`>`

The stores, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#55)

### `impl Workflow`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#57)

#### `pub fn from_env(env: &Env) -> Workflow`

Reads the section from the environment, starting from its defaults.

<a id="method.add_store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#73)

#### `pub fn add_store( &mut self, name: impl Into<String>, store: impl Into<StoreConfig>, ) -> &mut Workflow`

Adds a named store, replacing any store with the same name.

``` rust
use laravel::config::workflow::{DatabaseStore, Workflow};

let mut workflow = Workflow::default();
workflow.add_store("reporting", DatabaseStore::new().connection("reporting"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

### `impl Clone for Workflow`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

#### `fn clone(&self) -> Workflow`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

### `impl Debug for Workflow`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#41)

### `impl Default for Workflow`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#42)

#### `fn default() -> Workflow`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

### `impl Eq for Workflow`

<a id="impl-PartialEq-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

### `impl PartialEq for Workflow`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

#### `fn eq(&self, other: &Workflow) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#33)

### `impl StructuralPartialEq for Workflow`
