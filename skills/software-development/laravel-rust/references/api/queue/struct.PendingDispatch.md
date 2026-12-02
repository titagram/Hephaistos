> Laravel Rust 0.1.4 · `laravel::queue::PendingDispatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.PendingDispatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#51)

[laravel](../index.md)::[queue](index.md)

# Struct PendingDispatch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#51)

``` rust
pub struct PendingDispatch<J> { /* private fields */ }
```

A job on its way to the queue.

Choose where the job goes, then await the `PendingDispatch` to push the job. Awaiting returns the job’s [`JobId`](struct.JobId.md "struct laravel::queue::JobId"). The errors and panics of awaiting are listed on [`queue::dispatch`](fn.dispatch.md "fn laravel::queue::dispatch").

Inside a database transaction, Laravel holds the job until the transaction commits, and discards the job if the transaction rolls back, so a worker never runs the job against uncommitted data. Awaiting then returns as soon as the job is held. The job is pushed at most once, even if the code that committed stops waiting, and the job is lost if the process exits before the push. If the push fails, the transaction returns an [`AfterCommitError`](../db/struct.AfterCommitError.md "struct laravel::db::AfterCommitError"), and the data stays committed.

``` rust
use laravel::time::ToSpan;

ProcessPodcast { podcast_id: 42 }.dispatch().await?;

ProcessPodcast { podcast_id: 42 }
    .dispatch()
    .on_connection("database")
    .on_queue("podcasts")
    .delay(10.minutes())
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingDispatch%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#62)

### impl\<J\> [PendingDispatch](struct.PendingDispatch.md)\<J\>

where J: [Job](trait.Job.md),

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#78)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingDispatch<J>`

Push the job to this connection rather than the default one.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#84)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingDispatch<J>`

Push the job to this queue, rather than the queue that its options or connection choose.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#94)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingDispatch<J>`

Delay the job by a span such as `10.minutes()`, or until a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp").

The `sync` connection ignores the delay and runs the job immediately. An SQS FIFO queue refuses a delayed job.

<a id="method.on_group"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#104)

#### `pub fn on_group(self, group: impl Into<String>) -> PendingDispatch<J>`

Put the job in this message group on an SQS queue.

A FIFO queue runs a group’s jobs one at a time, in the order they were dispatched, and a released or retried job keeps its place at the front of its group. A standard queue divides its capacity fairly between groups. Other drivers ignore the group.

<a id="method.deduplication_id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#113)

#### `pub fn deduplication_id(self, id: impl Into<String>) -> PendingDispatch<J>`

Give the job this deduplication ID on an SQS FIFO queue.

The FIFO queue drops any job dispatched with the same ID in the next five minutes. Other queues ignore the ID.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingDispatch%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#49)

### impl\<J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingDispatch](struct.PendingDispatch.md)\<J\>

where J: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#49)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingDispatch%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#174)

### impl\<J\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingDispatch](struct.PendingDispatch.md)\<J\>

where J: [Job](trait.Job.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#175)

#### `type Output = Result<JobId, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#176)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<JobId, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/dispatch.rs#178)

#### `fn into_future(self) -> <PendingDispatch<J> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
