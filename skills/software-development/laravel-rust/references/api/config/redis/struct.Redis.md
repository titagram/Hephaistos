> Laravel Rust 0.1.4 · `laravel::config::redis::Redis` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/redis/struct.Redis.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#40)

[laravel](../../index.md)::[config](../index.md)::[redis](index.md)

# Struct Redis 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#40)

``` rust
pub struct Redis {
    pub default: String,
    pub connections: BTreeMap<String, ConnectionConfig>,
}
```

The named Redis connections, each to one server or to a cluster.

| Field                    | Variable                      | Default                              |
|--------------------------|-------------------------------|--------------------------------------|
| `default`                | None                          | `default`                            |
| `connections["default"]` | `REDIS_URL`, `REDIS_DB`       | `redis://127.0.0.1:6379`, database 0 |
| `connections["cache"]`   | `REDIS_URL`, `REDIS_CACHE_DB` | `redis://127.0.0.1:6379`, database 1 |

The connections need the `redis` feature. Reading the configuration doesn’t open any connection.

``` rust
use laravel::config::redis::{ConnectionConfig, Redis};
use laravel::config::{self, Env};

#[config::section]
fn redis(env: &Env) -> Redis {
    let mut redis = Redis::from_env(env);

    redis.add_connection(
        "reports",
        ConnectionConfig::new("redis://reports.internal:6379").database(2),
    );

    redis
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the connection that `laravel::redis::default_connection()` uses.

<a id="structfield.connections"></a>

[§](#structfield.connections)`connections: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>ConnectionConfig</code>](struct.ConnectionConfig.md)`>`

The connections, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Redis"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#55)

### `impl Redis`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#60)

#### `pub fn from_env(env: &Env) -> Redis`

Reads the section from the environment, starting from its defaults.

When `REDIS_URL` names a database, such as the `2` in `redis://redis.internal:6379/2`, both connections use that database, and `REDIS_DB` and `REDIS_CACHE_DB` are ignored.

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#95)

#### `pub fn add_connection( &mut self, name: impl Into<String>, connection: ConnectionConfig, ) -> &mut Redis`

Adds a named connection, replacing any connection with the same name.

``` rust
use laravel::config::redis::{ConnectionConfig, Redis};

let mut redis = Redis::default();
redis.add_connection("reports", ConnectionConfig::new("redis://reports.internal:6379"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Redis"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#39)

### `impl Clone for Redis`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#39)

#### `fn clone(&self) -> Redis`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Redis"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#39)

### `impl Debug for Redis`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Redis"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#49)

### `impl Default for Redis`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#50)

#### `fn default() -> Redis`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
