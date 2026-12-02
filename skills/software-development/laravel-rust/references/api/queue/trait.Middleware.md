> Laravel Rust 0.1.4 · `laravel::queue::Middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Middleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#48)

[laravel](../index.md)::[queue](index.md)

# Trait Middleware 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#48)

``` rust
pub trait Middleware: Send + 'static {
    // Required method
    fn handle(
        self,
        attempt: &Attempt,
        next: Next,
    ) -> impl Future<Output = Result<(), Error>> + Send;
}
```

Code that runs around a job’s `handle`, such as a check that decides whether the job runs now.

A job lists its middleware in a `middleware` method on its [`#[job]`](attr.job.md "attr laravel::queue::job") `impl` block, and the worker creates a fresh set for each attempt. A middleware runs the rest of the job with [`Next::run`](struct.Next.md#method.run "method laravel::queue::Next::run"). It may run code before and after that call, skip the rest of the job by not calling it, or release, delete, or fail the job through the [`Attempt`](struct.Attempt.md "struct laravel::queue::Attempt"):

``` rust
use laravel::queue::{Attempt, Middleware, Next};
use laravel::time::ToSpan;

pub struct WaitForMaintenance;

impl Middleware for WaitForMaintenance {
    async fn handle(self, attempt: &Attempt, next: Next) -> laravel::Result<()> {
        if Maintenance::is_down() {
            attempt.release(5.minutes());
            return Ok(());
        }

        next.run().await
    }
}
```

A middleware that skips `handle` without releasing, deleting, or failing the job lets the attempt succeed. The job’s `timeout` covers its middleware and `handle` together, and middleware don’t wrap the job’s `failed` hook. A job’s middleware are part of its type, so a change to them also applies to jobs that are already queued.

Most middleware are shorter to write as an async function marked with [`#[middleware]`](attr.middleware.md "attr laravel::queue::middleware"). That function’s parameters after `next` become the struct’s fields.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#52)

#### `fn handle( self, attempt: &Attempt, next: Next, ) -> impl Future<Output = Result<(), Error>> + Send`

Handle the attempt, usually by running the rest of the job with `next`.

An error fails the attempt, as an error from `handle` does.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
