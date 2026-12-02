> Laravel Rust 0.1.4 · `laravel::workflow::workflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/attr.workflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#99)

[laravel](../index.md)::[workflow](index.md)

# Attribute Macro workflow 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#99)

``` rust
#[workflow]
```

Make a [`Queueable`](../queue/trait.Queueable.md "trait laravel::queue::Queueable") struct a durable workflow.

Place the attribute on the `impl` block that holds the struct’s async `handle` method. `handle` consumes `self` and takes a [`&Run`](struct.Run.md "struct laravel::workflow::Run"). It may also take [`Inject<T>`](../container/struct.Inject.md "struct laravel::container::Inject") services and [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections, in any order. It returns `laravel::Result<T>`, where `T` is `()` or any type that serializes, and `T` becomes the run’s output.

The `impl` block may also hold an async `failed` method, which runs once when the run fails for good. It takes the error as an `&laravel::Error` argument, and the same kinds of services and config sections as `handle`.

The attribute adds a `start` method, implements [`Workflow`](trait.Workflow.md "trait laravel::workflow::Workflow"), and registers the workflow so a worker can find it by name. Both of its options are optional:

| Option                   | Meaning                                                             |
|--------------------------|---------------------------------------------------------------------|
| `name = "users.onboard"` | The name the store saves runs under. Defaults to the type’s path.   |
| `queue = "workflows"`    | The queue for the run’s jobs, unless the start names another queue. |

``` rust
use laravel::container::Inject;
use laravel::workflow::{Run, workflow};

#[derive(laravel::queue::Queueable)]
pub struct Checkout {
    pub order_id: i64,
}

#[workflow(name = "orders.checkout", queue = "workflows")]
impl Checkout {
    async fn handle(self, run: &Run, payments: Inject<Payments>) -> laravel::Result<String> {
        run.step("charge card", payments.charge(self.order_id)).await
    }

    async fn failed(self, error: &laravel::Error, payments: Inject<Payments>) {
        payments.alert(error).await;
    }
}
```

`handle` must take a `&Run`:

[ⓘ](attr.workflow.md)

``` rust
#[derive(laravel::queue::Queueable)]
struct NoRun;

#[laravel::workflow::workflow]
impl NoRun { async fn handle(self, id: i64) -> laravel::Result<()> { Ok(()) } }
```
