> Laravel Rust 0.1.4 · `laravel::queue::QueueManager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.QueueManager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#318)

[laravel](../index.md)::[queue](index.md)

# Struct QueueManager 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#318)

``` rust
pub struct QueueManager { /* private fields */ }
```

The application’s queue connections, by name.

Resolve the manager with [`manager`](fn.manager.md "fn laravel::queue::manager") or inject it with `Inject<QueueManager>`. The manager creates each connection’s driver the first time the connection is used, and keeps the driver for the life of the application.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-QueueManager"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#393)

### `impl QueueManager`

<a id="method.default_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#396)

#### `pub fn default_connection(&self) -> &str`

The default connection’s name, from `config.queue.default`.

<a id="method.connection_names"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#402)

#### `pub fn connection_names(&self) -> Vec<String>`

The names of every connection, sorted.

<a id="method.sizes"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#476)

#### `pub async fn sizes( &self, connection: &str, queue: &str, ) -> Result<Option<QueueSizes>, Error>`

Count the jobs on a connection’s queue by state.

Returns `None` when the connection’s driver can’t count its jobs. The `sync` and `discard` connections keep no jobs, so all their counts are zero. On SQS, the counts are estimates, `oldest_pending` is `None`, and a released job counts as reserved until its delay passes.

``` rust
let manager = laravel::queue::manager();

if let Some(sizes) = manager.sizes(manager.default_connection(), "podcasts").await? {
    println!("{} waiting, {} running", sizes.pending, sizes.reserved);
}
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the connection isn’t defined, its driver can’t be created, or its queue can’t be read.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-QueueManager"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#598)

### `impl Debug for QueueManager`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#599)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-QueueManagerInternals-for-QueueManager"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#358)

### `impl QueueManagerInternals for QueueManager`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#359)

#### `fn new( config: &Queue, drivers: Factories, services: Container, testing: bool, ) -> QueueManager`

Build a queue manager from configuration, registered drivers, and the container.

<a id="method.of"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#370)

#### `fn of(services: &Services) -> Inject<QueueManager>`

Resolve the application’s registered queue manager.

<a id="method.route"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#378)

#### `fn route( &self, connection: Option<&str>, queue: Option<&str>, ) -> Result<(String, String), Error>`

Return the connection and queue a job goes to. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/queue/trait.QueueManagerInternals.html#tymethod.route)

<a id="method.runs_inline"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#385)

#### `fn runs_inline(&self, connection: &str) -> Result<bool, Error>`

Whether a job sent to `connection` runs as soon as it’s sent, because it reaches a `sync` connection. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/queue/trait.QueueManagerInternals.html#tymethod.runs_inline)
