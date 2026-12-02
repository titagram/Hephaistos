> Laravel Rust 0.1.4 · `laravel::redis::RedisManager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.RedisManager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#36)

[laravel](../index.md)::[redis](index.md)

# Struct RedisManager 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#36)

``` rust
pub struct RedisManager { /* private fields */ }
```

The application’s Redis connections, by name. Registration and lookup never open a connection.

Resolve it with [`manager`](fn.manager.md "fn laravel::redis::manager") or inject it with `Inject<RedisManager>`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RedisManager"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#46)

### `impl RedisManager`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#48)

#### `pub fn new(config: &Redis) -> RedisManager`

Build a manager from configuration, without connecting.

<a id="method.default_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#63)

#### `pub fn default_connection(&self) -> Result<Connection, Error>`

Get the default connection, named by `config.redis.default`, without opening it.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the default connection isn’t defined, or when its configuration is invalid.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#73)

#### `pub fn connection(&self, name: &str) -> Result<Connection, Error>`

Get a connection by name, without opening it. Every lookup of a name shares one connection.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the name isn’t defined, or when its configuration is invalid, such as a URL that doesn’t parse or a cluster with a database other than 0.

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#102)

#### `pub fn add_connection(&self, name: impl Into<String>, config: ConnectionConfig)`

Add a connection, or replace the connection that has the same name, for future lookups. Handles to a replaced connection keep working, and the replaced connection closes once they’re all dropped.

``` rust
use laravel::config::redis::ConnectionConfig;

laravel::redis::manager().add_connection(
    "reports",
    ConnectionConfig::new("redis://reports.internal:6379"),
);
```

<a id="method.remove_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#115)

#### `pub fn remove_connection(&self, name: &str)`

Unregister a connection, so later lookups of `name` fail. Existing handles keep working, and the connection closes once they’re all dropped. An unknown name does nothing.

<a id="method.purge"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#126)

#### `pub fn purge(&self, name: &str)`

Replace a connection with a fresh one for future lookups. Existing handles keep working, and the old connection closes once they’re all dropped. An unknown name does nothing.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-RedisManager"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#136)

### `impl Debug for RedisManager`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis.rs#137)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
