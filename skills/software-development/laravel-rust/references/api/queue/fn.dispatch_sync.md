> Laravel Rust 0.1.4 · `laravel::queue::dispatch_sync` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.dispatch_sync.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#799)

[laravel](../index.md)::[queue](index.md)

# Function dispatch_sync 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#799)

``` rust
pub fn dispatch_sync<J>(
    job: J,
) -> impl Future<Output = Result<(), Error>> + Sendwhere
    J: Job,
```

Run a job immediately in this process instead of queueing it.

The job runs the way the `sync` connection runs it. The `dispatch_sync` method that [`#[job]`](attr.job.md "attr laravel::queue::job") adds to each job calls this function. The job runs in a fresh application context that starts with the dispatching context’s values, and it doesn’t wait for a database transaction to commit. When the job fails, its `failed` hook runs.

<a id="errors"></a>

## [§](#errors)Errors

Returns the job’s error, or the error from encoding or decoding the job.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or an `Application::scope`.
