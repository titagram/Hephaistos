> Laravel Rust 0.1.4 · `laravel::config::queue::RedisQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.RedisQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#360)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct RedisQueue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#360)

``` rust
pub struct RedisQueue {
    pub connection: String,
    pub queue: String,
    pub block_for: Option<ExactDuration>,
}
```

A connection that keeps jobs in Redis through a named Redis connection, with the `redis` driver. Needs the `redis` feature.

``` rust
use laravel::config::queue::RedisQueue;
use laravel::time::ToSpan;

let queue = RedisQueue::new()
    .connection("queues")
    .queue("emails")
    .block_for(5.seconds());
```

A queue’s keys start with `queues:{name}` and have no prefix, so applications that share a Redis server need different databases. The `queue:clear` command deletes every job on the queue, including running jobs.

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the Redis connection. The default is `default`.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue that jobs join when they don’t name one.

<a id="structfield.block_for"></a>

[§](#structfield.block_for)`block_for: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How long a worker waits for a job to be pushed when none is available, or `None` to return at once. Waiting needs a connection to one server, not to a cluster.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#370)

### `impl RedisQueue`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#374)

#### `pub fn new() -> RedisQueue`

Returns a connection that uses the `default` Redis connection and the `default` queue, and doesn’t wait for jobs.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#384)

#### `pub fn from_env(env: &Env) -> RedisQueue`

Returns a connection that reads `REDIS_QUEUE_CONNECTION` and `REDIS_QUEUE`. A variable that isn’t set keeps the default from [`RedisQueue::new`](#method.new "associated function laravel::config::queue::RedisQueue::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#396)

#### `pub fn connection(self, name: impl Into<String>) -> RedisQueue`

Sets the Redis connection.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#403)

#### `pub fn queue(self, queue: impl Into<String>) -> RedisQueue`

Sets the queue that jobs join when they don’t name one.

<a id="method.block_for"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#411)

#### `pub fn block_for( self, block_for: impl Into<ZonedDateTimeArithmetic>, ) -> RedisQueue`

Makes a worker wait up to `block_for` for a job to be pushed when none is available, so the worker takes the job as soon as it’s pushed. A zero duration doesn’t wait.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

### `impl Clone for RedisQueue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

#### `fn clone(&self) -> RedisQueue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

### `impl Debug for RedisQueue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#417)

### `impl Default for RedisQueue`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#418)

#### `fn default() -> RedisQueue`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

### `impl Eq for RedisQueue`

<a id="impl-From%3CRedisQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#199)

### `impl From<RedisQueue> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#200)

#### `fn from(queue: RedisQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

### `impl PartialEq for RedisQueue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

#### `fn eq(&self, other: &RedisQueue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RedisQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#359)

### `impl StructuralPartialEq for RedisQueue`
