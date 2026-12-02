> Laravel Rust 0.1.4 · `laravel::config::queue::CloudQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.CloudQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#659)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct CloudQueue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#659)

``` rust
pub struct CloudQueue {
    pub connection: SqsQueue,
    pub agent: Option<PathBuf>,
    pub events: String,
}
```

A connection to Laravel Cloud’s managed queues, with the `cloud` driver. Needs the `sqs` feature.

Laravel Cloud describes an application’s managed queues in `LARAVEL_CLOUD_MANAGED_QUEUES_CONFIG`, and [`Queue::from_env`](struct.Queue.md#method.from_env "associated function laravel::config::queue::Queue::from_env") reads that variable into the `cloud` connection, so applications don’t build the connection themselves. Managed queues are SQS queues. A worker for a single queue takes its jobs from Laravel Cloud’s agent when the agent is enabled, and from SQS otherwise.

The connection reports each job’s progress, and each job that fails for good, to Laravel Cloud’s event socket, which `LARAVEL_CLOUD_LOG_SOCKET` names. The `queue:failed`, `queue:forget`, and `queue:flush` commands don’t see the failed jobs that Laravel Cloud keeps. The Laravel Cloud dashboard retries those jobs by running `queue:retry` with a Laravel Cloud URL.

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>SqsQueue</code>](struct.SqsQueue.md)

The SQS connection behind the managed queues.

<a id="structfield.agent"></a>

[§](#structfield.agent)`agent: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)`>`

The agent’s Unix socket, when the agent is enabled.

<a id="structfield.events"></a>

[§](#structfield.events)`events: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The socket where Laravel Cloud receives queue events and failed jobs, such as `unix:///tmp/cloud-init.sock` or `tcp://127.0.0.1:9000`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

### `impl Clone for CloudQueue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

#### `fn clone(&self) -> CloudQueue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

### `impl Debug for CloudQueue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

### `impl Eq for CloudQueue`

<a id="impl-From%3CCloudQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#211)

### `impl From<CloudQueue> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#212)

#### `fn from(queue: CloudQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-FromStr-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#711)

### `impl FromStr for CloudQueue`

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#715)

#### `fn from_str(json: &str) -> Result<CloudQueue, <CloudQueue as FromStr>::Err>`

Parses Laravel Cloud’s JSON description of managed queues.

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#712)

#### `type Err = Error`

The associated error which can be returned from parsing.

<a id="impl-PartialEq-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

### `impl PartialEq for CloudQueue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

#### `fn eq(&self, other: &CloudQueue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-CloudQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#658)

### `impl StructuralPartialEq for CloudQueue`
