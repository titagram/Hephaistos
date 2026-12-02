> Laravel Rust 0.1.4 · `laravel::config::cache::Cache` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/struct.Cache.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#45)

[laravel](../../index.md)::[config](../index.md)::[cache](index.md)

# Struct Cache 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#45)

``` rust
pub struct Cache {
    pub default: String,
    pub prefix: String,
    pub stores: BTreeMap<String, StoreConfig>,
}
```

The named cache stores, each using a built-in or registered driver.

| Field     | Variable       | Default                                                                                               |
|-----------|----------------|-------------------------------------------------------------------------------------------------------|
| `default` | `CACHE_STORE`  | `memory`                                                                                              |
| `prefix`  | `CACHE_PREFIX` | The application’s name as a slug, such as `my_app_cache_`                                             |
| `stores`  |                | `memory`, `database`, `redis`, `discard`, and a `failover` store that tries `database`, then `memory` |

The `database` store reads `DB_CACHE_CONNECTION`, `DB_CACHE_TABLE`, `DB_CACHE_LOCK_CONNECTION`, and `DB_CACHE_LOCK_TABLE`. The `redis` store reads `REDIS_CACHE_CONNECTION` and `REDIS_CACHE_LOCK_CONNECTION`. Reading the configuration doesn’t open any store.

When `default` doesn’t name a configured store, the application doesn’t start. A store’s name isn’t part of its keys, so two stores that use the same table share their values.

``` rust
use laravel::config::cache::{Cache, DatabaseStore};
use laravel::config::{self, Env};

#[config::section]
fn cache(env: &Env) -> Cache {
    let mut cache = Cache::from_env(env);

    cache.add_store(
        "reports",
        DatabaseStore::new().connection("reporting").table("report_cache"),
    );

    cache
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the store that the `laravel::cache` helpers use when you don’t name one.

<a id="structfield.prefix"></a>

[§](#structfield.prefix)`prefix: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The prefix added to every key, so applications that share a store don’t overwrite each other’s values.

<a id="structfield.stores"></a>

[§](#structfield.stores)`stores: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>StoreConfig</code>](enum.StoreConfig.md)`>`

The stores, by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#73)

### `impl Cache`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#75)

#### `pub fn from_env(env: &Env) -> Cache`

Reads the section from the environment, starting from its defaults.

<a id="method.add_store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#97)

#### `pub fn add_store( &mut self, name: impl Into<String>, store: impl Into<StoreConfig>, ) -> &mut Cache`

Adds a named store, replacing any store with the same name.

``` rust
use laravel::config::cache::{Cache, DatabaseStore, StoreConfig};

let mut cache = Cache::default();
cache.add_store("local", StoreConfig::Memory);
cache.add_store("reports", DatabaseStore::new().table("report_cache"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

### `impl Clone for Cache`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

#### `fn clone(&self) -> Cache`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

### `impl Debug for Cache`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#55)

### `impl Default for Cache`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#56)

#### `fn default() -> Cache`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

### `impl Eq for Cache`

<a id="impl-PartialEq-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

### `impl PartialEq for Cache`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

#### `fn eq(&self, other: &Cache) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Cache"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#44)

### `impl StructuralPartialEq for Cache`
