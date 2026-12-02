> Laravel Rust 0.1.4 · `laravel::queue::batch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.batch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#780)

[laravel](../index.md)::[queue](index.md)

# Function batch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#780)

``` rust
pub fn batch<Kind>(jobs: impl IntoBatchJobs<Kind>) -> PendingBatch
```

Dispatch jobs as a batch and call its callbacks once they’ve all run.

Await the returned [`PendingBatch`](struct.PendingBatch.md "struct laravel::queue::PendingBatch") to dispatch every one of `jobs` at once. Once they’ve all run, the worker calls the batch’s [`then`](struct.PendingBatch.md#method.then "method laravel::queue::PendingBatch::then"), [`catch`](struct.PendingBatch.md#method.catch "method laravel::queue::PendingBatch::catch"), and [`finally`](struct.PendingBatch.md#method.finally "method laravel::queue::PendingBatch::finally") [callbacks](attr.callback.md "attr laravel::queue::callback"). `jobs` is a job or a [`chain`](fn.chain.md "fn laravel::queue::chain"), a tuple of jobs and chains of any types, or an iterable of jobs or chains of one type. This function consumes and encodes an iterable immediately.

Awaiting returns the batch’s [`BatchId`](struct.BatchId.md "struct laravel::queue::BatchId"), which you pass to [`find_batch`](fn.find_batch.md "fn laravel::queue::find_batch") to read the batch. Each job of the batch can read the ID with [`Attempt::batch_id`](struct.Attempt.md#method.batch_id "method laravel::queue::Attempt::batch_id"), add jobs to the batch with [`Attempt::add_to_batch`](struct.Attempt.md#method.add_to_batch "method laravel::queue::Attempt::add_to_batch"), and cancel the batch with [`Attempt::cancel_batch`](struct.Attempt.md#method.cancel_batch "method laravel::queue::Attempt::cancel_batch"). A batch that you pass to [`PendingChain::then`](struct.PendingChain.md#method.then "method laravel::queue::PendingChain::then") becomes a step of the chain.

<a id="errors"></a>

## [§](#errors)Errors

Awaiting fails when a job can’t be encoded, a job’s connection isn’t defined, the batches tables can’t be written, or a job can’t be dispatched. A job that can’t be dispatched also cancels the batch. On the `sync` connection, each job runs as soon as it’s dispatched, and the worker reports the jobs’ errors rather than returning them.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting panics outside a request, a command, or an `Application::scope`.
