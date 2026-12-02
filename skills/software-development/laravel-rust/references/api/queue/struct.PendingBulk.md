> Laravel Rust 0.1.4 · `laravel::queue::PendingBulk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.PendingBulk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#234)

[laravel](../index.md)::[queue](index.md)

# Struct PendingBulk 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#234)

``` rust
pub struct PendingBulk { /* private fields */ }
```

Several jobs on their way to the queue together.

Await the `PendingBulk` to push the jobs in as few round trips as the connection’s driver allows. Awaiting returns the jobs’ [`JobId`](struct.JobId.md "struct laravel::queue::JobId")s in order. The errors and panics of awaiting are listed on [`queue::bulk`](fn.bulk.md "fn laravel::queue::bulk").

Each job keeps its own options and middleware, and goes to its own queue unless [`on_queue`](#method.on_queue "method laravel::queue::PendingBulk::on_queue") chooses one queue for all of them. Inside a database transaction, Laravel holds the jobs until the transaction commits, as it does for a [`dispatch`](fn.dispatch.md "fn laravel::queue::dispatch").

``` rust
use laravel::queue;

let jobs = subscribers
    .into_iter()
    .map(|subscriber_id| NotifySubscriber { subscriber_id });

queue::bulk(jobs).on_queue("notifications").await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingBulk"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#241)

### `impl PendingBulk`

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#253)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingBulk`

Push the jobs to this connection rather than the default one.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#259)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingBulk`

Push the jobs to this queue, rather than the queues that their options or connection choose.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingBulk"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#232)

### `impl Debug for PendingBulk`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#232)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingBulk"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#292)

### `impl IntoFuture for PendingBulk`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#293)

#### `type Output = Result<Vec<JobId>, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#294)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<Vec<JobId>, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#296)

#### `fn into_future(self) -> <PendingBulk as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
