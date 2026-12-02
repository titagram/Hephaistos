> Laravel Rust 0.1.4 · `laravel::queue::PendingChain` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.PendingChain.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#340)

[laravel](../index.md)::[queue](index.md)

# Struct PendingChain 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#340)

``` rust
pub struct PendingChain { /* private fields */ }
```

A chain of jobs on its way to the queue.

Await the chain to dispatch its first step. Awaiting returns a [`ChainDispatched`](enum.ChainDispatched.md "enum laravel::queue::ChainDispatched") for that step. The errors and panics of awaiting are listed on [`queue::chain`](fn.chain.md "fn laravel::queue::chain").

The queue dispatches each job once the job before it succeeds or deletes itself. A job that releases itself runs again before the chain continues. A job that fails for good stops the chain, and the worker that ran the job calls the chain’s [`catch`](#method.catch "method laravel::queue::PendingChain::catch") callbacks with the error. Inside a database transaction, the chain waits for the transaction to commit, as a [`dispatch`](fn.dispatch.md "fn laravel::queue::dispatch") does.

``` rust
use laravel::queue;

queue::chain((
    ProcessPodcast { podcast_id },
    OptimizePodcast { podcast_id },
))
    .then(ReleasePodcast { podcast_id })
    .on_queue("podcasts")
    .catch(PodcastFailed { podcast_id })
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#346)

### `impl PendingChain`

<a id="method.then"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#361)

#### `pub fn then<Kind>(self, jobs: impl IntoJobs<Kind>) -> PendingChain`

Run `jobs` in order once the steps before them have succeeded.

`jobs` is a job, a tuple of jobs, an iterable of jobs of one type, or a batch.

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#370)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingChain`

Push every job in the chain to this connection rather than the default one.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#379)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingChain`

Push every job in the chain to this queue, rather than the queue that each job’s options or connection choose.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#391)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingChain`

Delay the chain’s first job by a span such as `10.minutes()`, or until a point in time.

The later jobs run as soon as the job before them finishes. Awaiting a delayed chain fails when the chain starts with a batch, and awaiting a batch fails when one of its jobs is a delayed chain.

<a id="method.catch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#400)

#### `pub fn catch(self, callback: impl ChainCatch) -> PendingChain`

Call `callback`’s `catch` method with the error if a job in the chain fails for good.

The chain stops after the failure, and the worker that ran the failed job calls the callback. Each call adds another callback.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#338)

### `impl Debug for PendingChain`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#338)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoBatchJob-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#714)

### `impl IntoBatchJob for PendingChain`

<a id="impl-IntoBatchJobs-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#726)

### `impl IntoBatchJobs for PendingChain`

<a id="impl-IntoFuture-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#448)

### `impl IntoFuture for PendingChain`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#449)

#### `type Output = Result<ChainDispatched, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#450)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<ChainDispatched, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#452)

#### `fn into_future(self) -> <PendingChain as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
