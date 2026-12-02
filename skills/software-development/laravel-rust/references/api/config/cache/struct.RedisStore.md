> Laravel Rust 0.1.4 · `laravel::config::cache::RedisStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cache/struct.RedisStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#395)

[laravel](../../index.md)::[config](../index.md)::[cache](index.md)

# Struct RedisStore 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#395)

``` rust
pub struct RedisStore {
    pub connection: String,
    pub lock_connection: String,
}
```

A store that keeps values and locks in Redis, with the `redis` driver.

Flushing the store runs `FLUSHDB` on its connection’s database, which removes every key in that database. Keep locks on a connection that uses another database, as the default does, so flushing the store keeps them. When both connections use the same database, a value and a lock with the same name share one key.

``` rust
use laravel::config::cache::RedisStore;

let store = RedisStore::new().connection("reports");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the Redis connection for values. The default is `cache`.

<a id="structfield.lock_connection"></a>

[§](#structfield.lock_connection)`lock_connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the Redis connection for locks. The default is `default`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#402)

### `impl RedisStore`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#406)

#### `pub fn new() -> RedisStore`

Returns a store that uses the `cache` Redis connection, with locks on the `default` connection.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#415)

#### `pub fn from_env(env: &Env) -> RedisStore`

Returns a store that reads `REDIS_CACHE_CONNECTION` and `REDIS_CACHE_LOCK_CONNECTION`. A variable that isn’t set keeps the default from [`RedisStore::new`](#method.new "associated function laravel::config::cache::RedisStore::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#426)

#### `pub fn connection(self, name: impl Into<String>) -> RedisStore`

Sets the Redis connection for values.

<a id="method.lock_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#433)

#### `pub fn lock_connection(self, name: impl Into<String>) -> RedisStore`

Sets the Redis connection for locks.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

### `impl Clone for RedisStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

#### `fn clone(&self) -> RedisStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

### `impl Debug for RedisStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#439)

### `impl Default for RedisStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#440)

#### `fn default() -> RedisStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

### `impl Eq for RedisStore`

<a id="impl-From%3CRedisStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#445)

### `impl From<RedisStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#446)

#### `fn from(store: RedisStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

### `impl PartialEq for RedisStore`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

#### `fn eq(&self, other: &RedisStore) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RedisStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cache.rs#394)

### `impl StructuralPartialEq for RedisStore`
