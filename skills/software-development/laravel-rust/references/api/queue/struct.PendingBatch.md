> Laravel Rust 0.1.4 · `laravel::queue::PendingBatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.PendingBatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#804)

[laravel](../index.md)::[queue](index.md)

# Struct PendingBatch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#804)

``` rust
pub struct PendingBatch { /* private fields */ }
```

A batch of jobs on its way to the queue.

Await the batch to dispatch every job at once. Awaiting returns the batch’s [`BatchId`](struct.BatchId.md "struct laravel::queue::BatchId"). The errors and panics of awaiting are listed on [`queue::batch`](fn.batch.md "fn laravel::queue::batch").

The jobs run side by side, on as many workers as pick them up. Once every job has run, the worker that ran the last job calls the batch’s [`then`](#method.then "method laravel::queue::PendingBatch::then") callbacks if every job succeeded, and its [`finally`](#method.finally "method laravel::queue::PendingBatch::finally") callbacks in every case. When the first job fails for good, its worker calls the [`catch`](#method.catch "method laravel::queue::PendingBatch::catch") callbacks with the job’s error and cancels the batch, unless the batch [allows failures](#method.allow_failures "method laravel::queue::PendingBatch::allow_failures"). Inside a database transaction, the batch waits for the transaction to commit, as a [`dispatch`](fn.dispatch.md "fn laravel::queue::dispatch") does.

``` rust
use laravel::queue;

let batch_id = queue::batch([
    ImportCsv { import_id, chunk: 1 },
    ImportCsv { import_id, chunk: 2 },
    ImportCsv { import_id, chunk: 3 },
])
.name("Import CSV")
.then(ImportFinished { import_id })
.catch(ImportFinished { import_id })
.await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#809)

### `impl PendingBatch`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#826)

#### `pub fn name(self, name: impl Into<String>) -> PendingBatch`

Give the batch a name, which [`Batch::name`](struct.Batch.md#method.name "method laravel::queue::Batch::name") returns.

<a id="method.then"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#836)

#### `pub fn then(self, callback: impl Then) -> PendingBatch`

Call `callback`’s `then` method once every job of the batch has succeeded.

A cancelled batch never calls the callback. Each call adds another callback.

<a id="method.catch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#844)

#### `pub fn catch(self, callback: impl Catch) -> PendingBatch`

Call `callback`’s `catch` method with the error when the first of the batch’s jobs fails for good.

Each call adds another callback.

<a id="method.finally"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#854)

#### `pub fn finally(self, callback: impl Finally) -> PendingBatch`

Call `callback`’s `finally` method once every job of the batch has run.

The callback runs whether each job succeeded, failed, or was skipped because the batch was cancelled. Each call adds another callback. A retried job that adds jobs to a finished batch, or continues its chain, makes the batch unfinished again. Once those new jobs have run, the worker calls `finally` again.

<a id="method.allow_failures"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#859)

#### `pub fn allow_failures(self) -> PendingBatch`

Keep the batch running when one of its jobs fails for good, rather than cancelling it.

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#867)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingBatch`

Push every job of the batch to this connection rather than the default one.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#876)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingBatch`

Push every job of the batch to this queue, rather than the queue that each job’s options or connection choose.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#802)

### `impl Debug for PendingBatch`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#802)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#901)

### `impl IntoFuture for PendingBatch`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#902)

#### `type Output = Result<BatchId, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#903)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<BatchId, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#905)

#### `fn into_future(self) -> <PendingBatch as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)

<a id="impl-IntoJobs-for-PendingBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#913)

### `impl IntoJobs for PendingBatch`

A batch can be a step of a chain, and the chain continues once every job of the batch has run.
