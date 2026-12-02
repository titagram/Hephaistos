> Laravel Rust 0.1.4 · `laravel::event::dispatch_background` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/fn.dispatch_background.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#553)

[laravel](../index.md)::[event](index.md)

# Function dispatch_background 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#553)

``` rust
pub fn dispatch_background<E>(event: E) -> Result<(), Error>where
    E: Send + Sync + 'static,
```

Dispatch an event in a background task, without waiting for its listeners.

The task broadcasts a [`Broadcast`](../broadcast/trait.Broadcast.md "trait laravel::broadcast::Broadcast") event first, then runs the listeners in order, in the caller’s context and tracing span. The error handler reports the listeners’ errors and panics. The task runs in this process, so it isn’t durable and isn’t retried. Server shutdown and the end of a console command wait for the task until their deadline, then cancel it. Nested command invocations, test command invocations, and runtimes that the application doesn’t manage don’t wait for the task.

Inside a database transaction, the task starts when the outermost transaction commits, and a rollback discards the event. Listeners marked `at_dispatch` also wait for the commit, because a background task can’t join the transaction.

<a id="errors"></a>

## [§](#errors)Errors

Fails when shutdown has begun, or when there’s no Tokio runtime to run the task.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or an `Application::scope`.

``` rust
struct OrderPlaced {
    id: u64,
}

async fn place_order() -> laravel::Result<()> {
    laravel::event::dispatch_background(OrderPlaced { id: 42 })?;

    Ok(())
}
```
