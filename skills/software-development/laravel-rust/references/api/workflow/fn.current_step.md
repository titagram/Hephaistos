> Laravel Rust 0.1.4 · `laravel::workflow::current_step` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.current_step.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#769)

[laravel](../index.md)::[workflow](index.md)

# Function current_step 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#769)

``` rust
pub fn current_step() -> CurrentStep
```

Return the step whose work is running.

The step has a stable [`key`](struct.CurrentStep.md#method.key "method laravel::workflow::CurrentStep::key") to use as an API’s idempotency key, and the try’s [`attempt`](struct.CurrentStep.md#method.attempt "method laravel::workflow::CurrentStep::attempt") number.

``` rust
use laravel::workflow;

async fn charge(stripe: &Stripe, cents: i64) -> laravel::Result<String> {
    let step = workflow::current_step();

    stripe.charge(cents, step.key()).await
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside a step’s work, such as in `handle` itself.
