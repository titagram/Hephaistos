> Laravel Rust 0.1.4 · `laravel::config::queue::Queue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.Queue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#47)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct Queue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#47)

``` rust
pub struct Queue {
    pub default: String,
    pub connections: BTreeMap<String, ConnectionConfig>,
    pub failed: FailedJobs,
    pub batches: DatabaseBatches,
}
```

The named queue connections, each using a driver, and where failed jobs and batches are kept.

| Field         | Variable                                              | Default                                                                          |
|---------------|-------------------------------------------------------|----------------------------------------------------------------------------------|
| `default`     | `QUEUE_CONNECTION`                                    | `database`                                                                       |
| `connections` |                                                       | `database`, `redis`, `sqs`, `sync`, and `discard`, plus `cloud` on Laravel Cloud |
| `failed`      | `DB_QUEUE_FAILED_CONNECTION`, `DB_QUEUE_FAILED_TABLE` | The `failed_jobs` table                                                          |

The `database` connection reads `DB_QUEUE_CONNECTION`, `DB_QUEUE_TABLE`, and `DB_QUEUE`. The `redis` connection reads `REDIS_QUEUE_CONNECTION` and `REDIS_QUEUE`, and the `sqs` connection reads the variables that [`SqsQueue::from_env`](struct.SqsQueue.md#method.from_env "associated function laravel::config::queue::SqsQueue::from_env") lists. Laravel Cloud sets `LARAVEL_CLOUD_MANAGED_QUEUES_CONFIG` for an application with managed queues. When that variable is set, the `cloud` connection uses the managed queues it describes. Reading the configuration doesn’t open any connection.

``` rust
use laravel::config::queue::{DatabaseQueue, Queue};
use laravel::config::{self, Env};

#[config::section]
fn queue(env: &Env) -> Queue {
    let mut queue = Queue::from_env(env);

    queue.add_connection(
        "reports",
        DatabaseQueue::new().connection("reporting").queue("reports"),
    );

    queue
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the connection that jobs are dispatched to when they don’t choose one.

<a id="structfield.connections"></a>

[§](#structfield.connections)`connections: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>ConnectionConfig</code>](enum.ConnectionConfig.md)`>`

The connections, keyed by name.

<a id="structfield.failed"></a>

[§](#structfield.failed)`failed: `[<code>FailedJobs</code>](enum.FailedJobs.md)

Where jobs that have failed for good are kept, so you can retry them.

<a id="structfield.batches"></a>

[§](#structfield.batches)`batches: `[<code>DatabaseBatches</code>](struct.DatabaseBatches.md)

Where batches keep their job counts and the outcome of each of their jobs.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#77)

### `impl Queue`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#79)

#### `pub fn from_env(env: &Env) -> Queue`

Reads the section from the environment, starting from its defaults.

<a id="method.add_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#109)

#### `pub fn add_connection( &mut self, name: impl Into<String>, connection: impl Into<ConnectionConfig>, ) -> &mut Queue`

Adds a named connection, replacing any connection with the same name.

``` rust
use laravel::config::queue::{ConnectionConfig, DatabaseQueue, Queue};

let mut queue = Queue::default();
queue.add_connection("testing", ConnectionConfig::Sync);
queue.add_connection("reports", DatabaseQueue::new().table("report_jobs"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

### `impl Clone for Queue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

#### `fn clone(&self) -> Queue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

### `impl Debug for Queue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#58)

### `impl Default for Queue`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#59)

#### `fn default() -> Queue`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

### `impl Eq for Queue`

<a id="impl-PartialEq-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

### `impl PartialEq for Queue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

#### `fn eq(&self, other: &Queue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#46)

### `impl StructuralPartialEq for Queue`
