> Laravel Rust 0.1.4 · `laravel::event::dispatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/fn.dispatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#446)

[laravel](../index.md)::[event](index.md)

# Function dispatch 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#446)

``` rust
pub fn dispatch<E>(event: E) -> impl Future<Output = Result<(), Error>> + Sendwhere
    E: Send + Sync + 'static,
```

Dispatch an event and await its listeners in registration order.

Dispatching runs every listener registered for this exact event type. When the event implements [`Broadcast`](../broadcast/trait.Broadcast.md "trait laravel::broadcast::Broadcast"), it’s broadcast first. An event with no listeners dispatches successfully. The first error stops the dispatch and returns to the caller, and earlier listeners’ side effects stay in place. Cancelling the returned future drops the current listener’s future and skips the remaining listeners. Listeners run in the caller’s task and context, so they resolve the same service instances as the caller.

Inside a database transaction, dispatching runs only the listeners registered with [`Dispatcher::listen_at_dispatch`](struct.Dispatcher.md#method.listen_at_dispatch "method laravel::event::Dispatcher::listen_at_dispatch"), or every listener of an [`#[event(at_dispatch)]`](derive.Event.md "derive laravel::event::Event") event, and then returns. It holds the broadcast and the other listeners until the outermost transaction commits, and discards them if the transaction rolls back. The held listeners run in the task that commits. If a held listener fails, the transaction returns an [`AfterCommitError`](../db/struct.AfterCommitError.md "struct laravel::db::AfterCommitError"), and the data stays committed.

<a id="errors"></a>

## [§](#errors)Errors

Returns a broadcast failure, a failure to resolve a listener’s services, or the first listener’s error.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting panics outside a request, a command, or an `Application::scope`.

``` rust
struct OrderPlaced {
    id: u64,
}

async fn place_order() -> laravel::Result<()> {
    laravel::event::dispatch(OrderPlaced { id: 42 }).await?;

    Ok(())
}
```
