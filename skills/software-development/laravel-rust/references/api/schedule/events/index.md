> Laravel Rust 0.1.4 · `laravel::schedule::events` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/events/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#6)

[laravel](../../index.md)::[schedule](../index.md)

# Module events 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#6)

Events the scheduler dispatches as tasks start, finish, fail, or are skipped.

Listen for them to report a failed task or record how long tasks take.

A failed task dispatches [`ScheduledTaskFinished`](struct.ScheduledTaskFinished.md "struct laravel::schedule::events::ScheduledTaskFinished") and then [`ScheduledTaskFailed`](struct.ScheduledTaskFailed.md "struct laravel::schedule::events::ScheduledTaskFailed"). A failed constraint or a failed [`on_one_runner`](../struct.Task.md#method.on_one_runner "method laravel::schedule::Task::on_one_runner") claim dispatches only `ScheduledTaskFailed`. A task that its environments or its schedule exclude dispatches nothing. An error from a listener makes `schedule:run` fail, but it doesn’t stop any task.

``` rust
use laravel::Application;
use laravel::event::Event;
use laravel::schedule::events::ScheduledTaskFailed;

Application::configure().with_events(|events, _| {
    events.listen(|event: Event<ScheduledTaskFailed>| async move {
        let result = &event.result;

        tracing::error!(task = %result.task.name, error = ?result.error, "Scheduled task failed");
    });
});
```

<a id="structs"></a>

## Structs

[ScheduledTaskFailed](struct.ScheduledTaskFailed.md)  
Dispatched when a task, one of its predicates or hooks, or a cache lock fails.

[ScheduledTaskFinished](struct.ScheduledTaskFinished.md)  
Dispatched after a task and its hooks finish, whether the task succeeded or failed.

[ScheduledTaskSkipped](struct.ScheduledTaskSkipped.md)  
Dispatched when a due task doesn’t run because a `when` or `skip` predicate excluded it, another server claimed it with [`on_one_runner`](../struct.Task.md#method.on_one_runner "method laravel::schedule::Task::on_one_runner"), or an earlier run holds its overlap lock.

[ScheduledTaskStarting](struct.ScheduledTaskStarting.md)  
Dispatched before a task’s `before` callbacks and the task itself run.
