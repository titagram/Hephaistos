> Laravel Rust 0.1.4 · `laravel::queue::chain` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.chain.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#723)

[laravel](../index.md)::[queue](index.md)

# Function chain 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#723)

``` rust
pub fn chain<Kind>(jobs: impl IntoJobs<Kind>) -> PendingChain
```

Chain jobs so that each one runs after the one before it succeeds.

Await the returned [`PendingChain`](struct.PendingChain.md "struct laravel::queue::PendingChain") to dispatch the first of `jobs`. Each later job is dispatched once the job before it succeeds. `jobs` is a job, a tuple of jobs of any types, an iterable of jobs of one type, or a batch, and [`then`](struct.PendingChain.md#method.then "method laravel::queue::PendingChain::then") adds more steps.

Awaiting returns a [`ChainDispatched`](enum.ChainDispatched.md "enum laravel::queue::ChainDispatched") that identifies the first step. The rest of the chain travels in each job’s payload, so the worker that runs a job dispatches the next one. A job may add steps to its chain while it runs, with [`Attempt::prepend_to_chain`](struct.Attempt.md#method.prepend_to_chain "method laravel::queue::Attempt::prepend_to_chain") and [`Attempt::append_to_chain`](struct.Attempt.md#method.append_to_chain "method laravel::queue::Attempt::append_to_chain").

<a id="errors"></a>

## [§](#errors)Errors

Awaiting fails in the same cases as [`dispatch`](fn.dispatch.md "fn laravel::queue::dispatch"): when the connection isn’t defined, a job can’t be encoded, or the connection can’t accept the first job. It also fails when the chain has no steps, or when a chain that starts with a batch has a delay. A chain that starts with a batch also needs the batches tables.

On the `sync` connection, each job runs as soon as it’s dispatched. Awaiting returns a job’s error, but a batch reports its jobs’ errors instead, and cancels itself unless it allows failures.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting panics outside a request, a command, or an `Application::scope`.
