> Laravel Rust 0.1.4 · `laravel::config::cache::StoreConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/enum.StoreConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#107)

[laravel](../../index.md)::[config](../index.md)::[cache](index.md)

# Enum StoreConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#107)

``` rust
#[non_exhaustive]pub enum StoreConfig {
    Memory,
    Database(DatabaseStore),
    Redis(RedisStore),
    Discard,
    Failover(FailoverStore),
    Custom(CustomStore),
}
```

Where a named store keeps its values.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Memory"></a>

### Memory

Keeps values in the application’s memory for as long as the application runs. Each application has its own memory store, so tests never share cached values.

<a id="variant.Database"></a>

### Database([DatabaseStore](struct.DatabaseStore.md))

Keeps values in a database table. The application creates the table with the cache table schema.

<a id="variant.Redis"></a>

### Redis([RedisStore](struct.RedisStore.md))

Keeps values in Redis, through a named Redis connection. Needs the `redis` feature. Without the feature, every operation on the store fails, so a failover store moves on to its next store.

<a id="variant.Discard"></a>

### Discard

Keeps nothing, so every read misses. Use it to turn caching off.

<a id="variant.Failover"></a>

### Failover([FailoverStore](struct.FailoverStore.md))

Keeps values in the first of several other stores that works. To learn more, read [`StoreConfig::failover`](#method.failover "associated function laravel::config::cache::StoreConfig::failover").

<a id="variant.Custom"></a>

### Custom([CustomStore](struct.CustomStore.md))

Keeps values with a driver that the application or a package registers by name. To learn more, read [`StoreConfig::custom`](#method.custom "associated function laravel::config::cache::StoreConfig::custom").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#128)

### `impl StoreConfig`

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#141)

#### `pub fn custom(driver: impl Into<String>) -> CustomStore`

Returns a store that uses a driver registered with [`Drivers::extend`](../../cache/struct.Drivers.md#method.extend).

``` rust
use laravel::config::cache::{Cache, StoreConfig};

let mut cache = Cache::default();
cache.add_store("dynamodb", StoreConfig::custom("dynamodb"));
```

When several stores use the same driver with different options, give each store its own [settings](struct.CustomStore.md#method.settings "method laravel::config::cache::CustomStore::settings").

<a id="method.failover"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#170)

#### `pub fn failover( stores: impl IntoIterator<Item = impl Into<String>>, ) -> StoreConfig`

Returns a store that uses the named stores in order. Each operation uses the first store that doesn’t fail, so the cache keeps working while one store is down.

When a store fails, operations skip it for the next 10 seconds, then try it again. The last store is never skipped, and when every store fails, the operation returns the last store’s error. An error about the value itself, such as incrementing a value that isn’t an integer, doesn’t fail over. The store that holds the value returns it.

The failover store doesn’t copy values between stores. A value written to a later store during an outage is hidden while the first store works. It can reappear during a later outage, even after it’s forgotten or flushed.

Locks always use the first store, so while that store is down, lock operations return its error. The application doesn’t start unless each name is a configured store and none of the stores leads back to this one.

``` rust
use laravel::config::cache::{Cache, StoreConfig};

let mut cache = Cache::default();
cache.add_store("resilient", StoreConfig::failover(["database", "memory"]));
```

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#178)

#### `pub fn driver(&self) -> &str`

Returns the name of the driver that keeps the store’s values.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

### `impl Clone for StoreConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

#### `fn clone(&self) -> StoreConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

### `impl Debug for StoreConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

### `impl Eq for StoreConfig`

<a id="impl-From%3CCustomStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#238)

### `impl From<CustomStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#239)

#### `fn from(store: CustomStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-From%3CDatabaseStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#376)

### `impl From<DatabaseStore> for StoreConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#377)

#### `fn from(store: DatabaseStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-From%3CRedisStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#445)

### `impl From<RedisStore> for StoreConfig`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#446)

#### `fn from(store: RedisStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

### `impl PartialEq for StoreConfig`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

#### `fn eq(&self, other: &StoreConfig) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#105)

### `impl StructuralPartialEq for StoreConfig`
