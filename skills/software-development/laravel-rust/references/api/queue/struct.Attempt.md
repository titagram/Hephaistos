> Laravel Rust 0.1.4 · `laravel::queue::Attempt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.Attempt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#40)

[laravel](../index.md)::[queue](index.md)

# Struct Attempt 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#40)

``` rust
pub struct Attempt { /* private fields */ }
```

One run of a job, with the job’s ID, where the job came from, and how many times it has run.

A job’s `handle` may take `&Attempt` to ask the queue to release the job for later, delete it, or fail it without retrying. Each request takes effect once `handle` returns, and a later request replaces an earlier one:

``` rust
use laravel::container::Inject;
use laravel::queue::{Attempt, job};
use laravel::time::ToSpan;

#[derive(laravel::queue::Queueable)]
pub struct ProcessPodcast {
    pub podcast_id: i64,
}

#[job]
impl ProcessPodcast {
    async fn handle(self, audio: Inject<AudioProcessor>, attempt: &Attempt) {
        if audio.is_busy().await {
            attempt.release(30.seconds());
        }
    }
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Attempt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#67)

### `impl Attempt`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#86)

#### `pub const fn id(&self) -> JobId`

The job’s ID, assigned when it was dispatched.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#92)

#### `pub const fn name(&self) -> &'static str`

The job’s name, as `#[job]` registered the job.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#98)

#### `pub fn connection(&self) -> &str`

The connection the job came from, such as `database`.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#104)

#### `pub fn queue(&self) -> &str`

The queue the job came from, such as `default`.

<a id="method.number"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#110)

#### `pub const fn number(&self) -> u32`

The number of this run, starting at 1.

<a id="method.release"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#122)

#### `pub fn release(&self, delay: impl Into<ZonedDateTimeArithmetic>)`

Put the job back on its queue to run again after `delay`.

The next run is another attempt, so it counts toward the job’s tries. The `sync` connection doesn’t run released jobs again.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#127)

#### `pub fn delete(&self)`

Remove the job from its queue without running it again or failing it.

<a id="method.fail"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#132)

#### `pub fn fail(&self, error: impl Into<Error>)`

Fail the job for good without retrying it, and run its `failed` hook with `error`.

<a id="method.prepend_to_chain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#153)

#### `pub fn prepend_to_chain<Kind>(&self, jobs: impl IntoJobs<Kind>)`

Run `jobs` next, in order, before the rest of the chain.

`jobs` is a job, a tuple of jobs, or an iterable of jobs of one type. A job that isn’t in a chain starts one. The jobs join the chain only if this attempt succeeds or deletes the job.

If a job can’t be encoded, this calls [`fail`](#method.fail "method laravel::queue::Attempt::fail") with the encoding error.

<a id="method.append_to_chain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#168)

#### `pub fn append_to_chain<Kind>(&self, jobs: impl IntoJobs<Kind>)`

Run `jobs` in order at the end of the chain, after every job already in the chain.

`jobs` is a job, a tuple of jobs, or an iterable of jobs of one type. A job that isn’t in a chain starts one. The jobs join the chain only if this attempt succeeds or deletes the job.

If a job can’t be encoded, this calls [`fail`](#method.fail "method laravel::queue::Attempt::fail") with the encoding error.

<a id="method.batch_id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#177)

#### `pub const fn batch_id(&self) -> Option<BatchId>`

The ID of the batch the job belongs to, or `None` when the job isn’t in a batch.

<a id="method.add_to_batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#190)

#### `pub fn add_to_batch<Kind>(&self, jobs: impl IntoBatchJobs<Kind>)`

Add `jobs` to this job’s batch.

`jobs` is a job or chain, a tuple of jobs and chains, or an iterable of jobs or chains. The new jobs join the batch only if this attempt succeeds or deletes the job, and they’re dispatched to the same place as the batch’s other jobs. The batch doesn’t finish until the new jobs have run.

If the job isn’t one of a batch’s jobs, or a job can’t be encoded, this calls [`fail`](#method.fail "method laravel::queue::Attempt::fail") with the error.

<a id="method.cancel_batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#209)

#### `pub fn cancel_batch(&self)`

Cancel this job’s batch once this attempt ends, however the attempt ends.

The batch skips its jobs that haven’t run yet, and its `then` callbacks never run. When the job isn’t in a batch, this method does nothing.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Attempt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#39)

### `impl Debug for Attempt`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/attempt.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
