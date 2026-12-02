> Laravel Rust 0.1.4 · `laravel::config::redis::ConnectionConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/redis/struct.ConnectionConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#128)

[laravel](../../index.md)::[config](../index.md)::[redis](index.md)

# Struct ConnectionConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#128)

``` rust
pub struct ConnectionConfig {
    pub source: Source,
    pub database: Option<u32>,
    pub connect_timeout: ExactDuration,
    pub response_timeout: Option<ExactDuration>,
}
```

A Redis connection: what it connects to, its database, and its timeouts.

The `Debug` output redacts the source, which may contain credentials.

``` rust
use laravel::config::redis::ConnectionConfig;
use laravel::time::ToSpan;

let mut connection =
    ConnectionConfig::new("rediss://app:secret@redis.internal:6380").database(2);

connection.response_timeout = Some(10.seconds().into());
```

<a id="fields"></a>

## Fields

<a id="structfield.source"></a>

[§](#structfield.source)`source: `[<code>Source</code>](enum.Source.md)

What the connection connects to, as one server’s URL or as a cluster’s nodes.

<a id="structfield.database"></a>

[§](#structfield.database)`database: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)`>`

The database to select instead of the URL’s database. A cluster has only database 0.

<a id="structfield.connect_timeout"></a>

[§](#structfield.connect_timeout)`connect_timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long opening a connection may take. The default is 1 second.

<a id="structfield.response_timeout"></a>

[§](#structfield.response_timeout)`response_timeout: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How long a command may wait for its response, or `None` to wait without a limit. The default is 5 seconds.

The timeout doesn’t apply to [dedicated connections](../../redis/struct.Connection.md#method.dedicated), which blocking commands use.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#143)

### `impl ConnectionConfig`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#150)

#### `pub fn new(url: impl Into<String>) -> ConnectionConfig`

Returns a connection to one server, such as `redis://127.0.0.1:6379/0`. The application parses the URL when the connection is looked up.

A `redis://` URL connects over TCP, a `rediss://` URL connects over TLS, and a URL such as `redis+unix:///path/to/redis.sock` connects over a Unix socket. The URL’s path selects the database, unless [`database`](#method.database "method laravel::config::redis::ConnectionConfig::database") sets it.

<a id="method.cluster"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#165)

#### `pub fn cluster( nodes: impl IntoIterator<Item = impl Into<String>>, ) -> ConnectionConfig`

Returns a connection to a Redis Cluster through any of its nodes, such as `redis://10.0.0.1:6379`.

``` rust
use laravel::config::redis::ConnectionConfig;

let config = ConnectionConfig::cluster([
    "redis://10.0.0.1:6379",
    "redis://10.0.0.2:6379",
]);
```

<a id="method.database"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#180)

#### `pub const fn database(self, database: u32) -> ConnectionConfig`

Selects a database instead of the URL’s database.

<a id="method.connect_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#189)

#### `pub fn connect_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> ConnectionConfig`

Sets how long opening a connection may take, such as `3.seconds()`. The default is 1 second.

<a id="method.response_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#207)

#### `pub fn response_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> ConnectionConfig`

Sets how long a command may wait for its response, such as `10.seconds()`. The default is 5 seconds.

``` rust
use laravel::config::redis::ConnectionConfig;
use laravel::time::ToSpan;

let connection = ConnectionConfig::new("redis://127.0.0.1:6379")
    .connect_timeout(3.seconds())
    .response_timeout(10.seconds());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#127)

### `impl Clone for ConnectionConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#127)

#### `fn clone(&self) -> ConnectionConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#127)

### `impl Debug for ConnectionConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#127)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
