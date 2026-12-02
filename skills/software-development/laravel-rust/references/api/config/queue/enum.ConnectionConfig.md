> Laravel Rust 0.1.4 · `laravel::config::queue::ConnectionConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/enum.ConnectionConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#119)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Enum ConnectionConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#119)

``` rust
#[non_exhaustive]pub enum ConnectionConfig {
    Database(DatabaseQueue),
    Redis(RedisQueue),
    Sqs(SqsQueue),
    Cloud(CloudQueue),
    Sync,
    Discard,
    Custom(CustomConnection),
}
```

Where a named connection keeps its jobs.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Database"></a>

### Database([DatabaseQueue](struct.DatabaseQueue.md))

Keeps jobs in a database table. The application creates the table with the jobs table schema.

<a id="variant.Redis"></a>

### Redis([RedisQueue](struct.RedisQueue.md))

Keeps jobs in Redis, through a named Redis connection. Needs the `redis` feature.

<a id="variant.Sqs"></a>

### Sqs([SqsQueue](struct.SqsQueue.md))

Keeps jobs in Amazon SQS queues. Needs the `sqs` feature.

<a id="variant.Cloud"></a>

### Cloud([CloudQueue](struct.CloudQueue.md))

Keeps jobs in Laravel Cloud’s managed queues, which are SQS queues. Needs the `sqs` feature.

<a id="variant.Sync"></a>

### Sync

Keeps no jobs. Each job runs as soon as it’s dispatched, in the dispatching process.

<a id="variant.Discard"></a>

### Discard

Keeps no jobs. Each job is discarded, so use it to turn queued work off.

<a id="variant.Custom"></a>

### Custom([CustomConnection](struct.CustomConnection.md))

Keeps jobs with a driver that the application or a package registers by name. To learn more, read [`ConnectionConfig::custom`](#method.custom "associated function laravel::config::queue::ConnectionConfig::custom").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#139)

### `impl ConnectionConfig`

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#155)

#### `pub fn custom(driver: impl Into<String>) -> CustomConnection`

Returns a connection that uses a driver registered with [`Drivers::extend`](../../queue/struct.Drivers.md#method.extend).

``` rust
use laravel::config::queue::{ConnectionConfig, Queue};

let mut queue = Queue::default();
queue.add_connection(
    "beanstalkd",
    ConnectionConfig::custom("beanstalkd").queue("emails"),
);
```

When several connections use the same driver with different options, give each connection its own [settings](struct.CustomConnection.md#method.settings "method laravel::config::queue::CustomConnection::settings").

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#166)

#### `pub fn driver(&self) -> &str`

Returns the name of the connection’s driver: `database`, `redis`, `sqs`, `cloud`, `sync`, `discard`, or a registered driver’s name.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#181)

#### `pub fn queue(&self) -> &str`

Returns the queue that the connection’s jobs join when neither the job nor its dispatch names one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

### `impl Clone for ConnectionConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

#### `fn clone(&self) -> ConnectionConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

### `impl Debug for ConnectionConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

### `impl Eq for ConnectionConfig`

<a id="impl-From%3CCloudQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#211)

### `impl From<CloudQueue> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#212)

#### `fn from(queue: CloudQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-From%3CCustomConnection%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#217)

### `impl From<CustomConnection> for ConnectionConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#218)

#### `fn from(connection: CustomConnection) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-From%3CDatabaseQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#193)

### `impl From<DatabaseQueue> for ConnectionConfig`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#194)

#### `fn from(queue: DatabaseQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-From%3CRedisQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#199)

### `impl From<RedisQueue> for ConnectionConfig`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#200)

#### `fn from(queue: RedisQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-From%3CSqsQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#205)

### `impl From<SqsQueue> for ConnectionConfig`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#206)

#### `fn from(queue: SqsQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

### `impl PartialEq for ConnectionConfig`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

#### `fn eq(&self, other: &ConnectionConfig) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#117)

### `impl StructuralPartialEq for ConnectionConfig`
