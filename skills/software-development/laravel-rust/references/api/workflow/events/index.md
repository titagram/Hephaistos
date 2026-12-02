> Laravel Rust 0.1.4 · `laravel::workflow::events` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/events/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#20)

[laravel](../../index.md)::[workflow](../index.md)

# Module events 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#20)

Events that a workflow run dispatches when it ends.

The run’s jobs also dispatch the queue’s [`JobProcessed`](../../queue/events/struct.JobProcessed.md "struct laravel::queue::events::JobProcessed") and [`JobFailed`](../../queue/events/struct.JobFailed.md "struct laravel::queue::events::JobFailed") events. Listeners run in the run’s context, so they see the context values the run started with:

``` rust
use laravel::Application;
use laravel::event::Event;
use laravel::workflow::events::RunFailed;

Application::configure().with_events(|events, _| {
    events.listen(|event: Event<RunFailed>| async move {
        tracing::error!(run = %event.run_id, error = %event.error, "A workflow run failed");
    });
});
```

<a id="structs"></a>

## Structs

[RunCancelled](struct.RunCancelled.md)  
Dispatched when [`workflow::cancel`](../fn.cancel.md "fn laravel::workflow::cancel") or `workflow:cancel` cancels a run.

[RunCompleted](struct.RunCompleted.md)  
Dispatched when a run’s workflow returns.

[RunFailed](struct.RunFailed.md)  
Dispatched when a run fails for good, after the workflow’s `failed` hook runs.
