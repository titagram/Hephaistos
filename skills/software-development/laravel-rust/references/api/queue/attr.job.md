> Laravel Rust 0.1.4 · `laravel::queue::job` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/attr.job.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#89)

[laravel](../index.md)::[queue](index.md)

# Attribute Macro job 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#89)

``` rust
#[job]
```

Make a [`Queueable`](derive.Queueable.md "derive laravel::queue::Queueable") struct a queued job.

Place the attribute on the `impl` block that holds the job’s async `handle` method. `handle` consumes `self` and may take [`Inject<T>`](../container/struct.Inject.md "struct laravel::container::Inject") services, [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections, and an [`&Attempt`](struct.Attempt.md "struct laravel::queue::Attempt"), in any order. It returns `()` or `laravel::Result<()>`.

The `impl` block may also define these optional methods:

- An async `failed` method, which runs once after the job has failed for good. It receives the error as an `&laravel::Error` argument and may take the same kinds of arguments as `handle`.
- A `middleware` method that takes `&self` and returns the [`Middleware`](trait.Middleware.md "trait laravel::queue::Middleware") that wraps `handle` on each attempt. It may return one middleware, a tuple of middleware, an `Option`, or a [`MiddlewareGroup`](struct.MiddlewareGroup.md "struct laravel::queue::MiddlewareGroup").
- A `debounce_id` method that takes `&self` and returns the job’s [debounce ID](trait.Job.md#method.debounce_id "method laravel::queue::Job::debounce_id") as any type that implements `Display`. The job also needs the `debounce_for` option.

The attribute implements [`Job`](trait.Job.md "trait laravel::queue::Job"), adds `dispatch` and `dispatch_sync` methods, and registers the job by name so that a worker can find it. Each of the following options is optional:

| Option                                                              | Meaning                                                                                            |
|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `name = "podcasts.process"`                                         | The name the job is stored under. Defaults to the type’s path                                      |
| `queue = "podcasts"`                                                | The queue the job joins when its dispatch doesn’t name another                                     |
| `tries = 3`                                                         | How many times the job may run, counting releases                                                  |
| `max_errors = 2`                                                    | How many of the job’s runs may fail                                                                |
| `backoff = 30.seconds()` or `backoff = [10.seconds(), 1.minutes()]` | How long to wait before each retry                                                                 |
| `timeout = 2.minutes()`                                             | How long one attempt may run                                                                       |
| `retry_for = 1.hours()`                                             | How long after dispatch the job may be retried. Replaces the `tries` limit                         |
| `debounce_for = 30.seconds()`                                       | How long each dispatch waits. Only the latest dispatch with the same debounce ID runs              |
| `max_wait = 2.minutes()`                                            | How long later dispatches may keep replacing earlier ones before one runs. Requires `debounce_for` |
| `fail_when_missing_models`                                          | Fail the job for good, rather than delete it, when one of its models’ rows is gone                 |

Each duration is a span such as `30.seconds()`, or any other value that converts into `jiff::ZonedDateTimeArithmetic`. The attribute imports [`ToSpan`](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html "trait laravel::prelude::ToSpan") so that these spans compile without another `use`.

``` rust
use laravel::container::Inject;
use laravel::queue::{Attempt, job};

#[derive(laravel::queue::Queueable)]
pub struct SendInvoice {
    pub invoice_id: i64,
}

#[job(name = "invoices.send", tries = 5, backoff = 1.minutes())]
impl SendInvoice {
    async fn handle(self, invoices: Inject<Invoices>, attempt: &Attempt) -> laravel::Result<()> {
        invoices.send(self.invoice_id).await
    }

    async fn failed(self, error: &laravel::Error, invoices: Inject<Invoices>) {
        invoices.alert(error).await;
    }
}
```

[ⓘ](attr.job.md)

``` rust
#[derive(laravel::queue::Queueable)]
struct Invalid;
#[laravel::queue::job(tries = 0)]
impl Invalid { async fn handle(self) {} }
```

[ⓘ](attr.job.md)

``` rust
#[derive(laravel::queue::Queueable)]
struct WaitsWithoutDebouncing;
#[laravel::queue::job(max_wait = 2.minutes())]
impl WaitsWithoutDebouncing { async fn handle(self) {} }
```

[ⓘ](attr.job.md)

``` rust
struct NotSerializable;
#[laravel::queue::job]
impl NotSerializable { async fn handle(self) {} }
```
