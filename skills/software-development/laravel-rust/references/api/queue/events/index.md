> Laravel Rust 0.1.4 · `laravel::queue::events` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/events/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#18)

[laravel](../../index.md)::[queue](../index.md)

# Module events 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#18)

Events that the queue worker dispatches as it processes jobs.

The `sync` connection and `dispatch_sync` don’t dispatch these events. Listeners run in the job’s context, so they see the context values that the job was dispatched with and the values it added while it ran:

``` rust
use laravel::Application;
use laravel::event::Event;
use laravel::queue::events::JobFailed;

Application::configure().with_events(|events, _| {
    events.listen(|event: Event<JobFailed>| async move {
        tracing::error!(
            job = %event.job.name,
            error = %event.error,
            "A job failed for good",
        );
    });
});
```

<a id="structs"></a>

## Structs

[JobFailed](struct.JobFailed.md)  
The event dispatched when a job fails for good, after the job’s `failed` hook runs.

[JobInfo](struct.JobInfo.md)  
The job that an event is about, and where the job ran.

[JobProcessed](struct.JobProcessed.md)  
The event dispatched after each attempt of a job, however the attempt ended.

<a id="enums"></a>

## Enums

[JobOutcome](enum.JobOutcome.md)  
How an attempt of a job ended.
