> Laravel Rust 0.1.4 · `laravel::queue::bulk` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.bulk.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#750)

[laravel](../index.md)::[queue](index.md)

# Function bulk 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#750)

``` rust
pub fn bulk<Kind>(jobs: impl IntoJobs<Kind>) -> PendingBulk
```

Push several jobs at once.

Await the returned [`PendingBulk`](struct.PendingBulk.md "struct laravel::queue::PendingBulk") to push `jobs` in order, in as few round trips as the connection’s driver allows. `jobs` is a job, a tuple of jobs of any types, or an iterable of jobs of one type. This function consumes and encodes an iterable immediately.

Awaiting returns the jobs’ [`JobId`](struct.JobId.md "struct laravel::queue::JobId")s in order. Unlike a [`batch`](fn.batch.md "fn laravel::queue::batch"), the jobs aren’t tracked together, so they don’t need the batches tables. A debounced job is pushed on its own. Inside a database transaction, the jobs wait for the transaction to commit, and Laravel discards them if the transaction rolls back.

<a id="errors"></a>

## [§](#errors)Errors

Awaiting fails when the connection isn’t defined, a job can’t be encoded, `jobs` holds a batch, or the connection can’t accept the jobs. When the connection fails partway, the jobs before the failing one may already be pushed. On the `sync` connection, each job runs as soon as it’s pushed, and awaiting returns the first job error.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting panics outside a request, a command, or an `Application::scope`.
