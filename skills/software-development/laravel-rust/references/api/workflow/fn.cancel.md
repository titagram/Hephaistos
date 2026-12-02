> Laravel Rust 0.1.4 · `laravel::workflow::cancel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.cancel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#366)

[laravel](../index.md)::[workflow](index.md)

# Function cancel 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#366)

``` rust
pub fn cancel(id: RunId) -> PendingCancel
```

Cancel a run, so nothing advances it again, and dispatch [`RunCancelled`](events/struct.RunCancelled.md "struct laravel::workflow::events::RunCancelled").

A step that’s already running finishes, but nothing starts after it. Awaiting the cancel returns `false` if the run doesn’t exist or has already completed, failed, or been cancelled. You may give the cancel a [`reason`](struct.PendingCancel.md#method.reason "method laravel::workflow::PendingCancel::reason"), which `workflow:show` and the event show:

``` rust
laravel::workflow::cancel(run_id).reason("the customer closed their account").await?;
```

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
