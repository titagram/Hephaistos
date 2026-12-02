> Laravel Rust 0.1.4 · `laravel::queue::dispatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.dispatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#692)

[laravel](../index.md)::[queue](index.md)

# Function dispatch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#692)

``` rust
pub fn dispatch<J>(job: J) -> PendingDispatch<J>where
    J: Job,
```

Dispatch a job to its queue.

Await the returned [`PendingDispatch`](struct.PendingDispatch.md "struct laravel::queue::PendingDispatch") to push the job. Before you await it, you may choose the job’s connection, queue, and delay. The `dispatch` method that [`#[job]`](attr.job.md "attr laravel::queue::job") adds to each job calls this function.

Awaiting returns the job’s [`JobId`](struct.JobId.md "struct laravel::queue::JobId"). Inside a database transaction, the job waits for the transaction to commit, and Laravel discards the job if the transaction rolls back.

<a id="errors"></a>

## [§](#errors)Errors

Awaiting fails when the connection isn’t defined, the job can’t be encoded, or the connection can’t accept the job. A job on the `sync` connection runs as soon as it’s pushed, so awaiting also returns the job’s own error.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting panics outside a request, a command, or an `Application::scope`.
