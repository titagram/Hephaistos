> Laravel Rust 0.1.4 · `laravel::event` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/event.rs#1)

[laravel](../index.md)

# Module event 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/event.rs#1)

Events: typed values that listeners react to, with injected services.

When a customer places an order, the order code can dispatch one event, and listeners send the receipt and write the audit log without the order code knowing about either. This module provides the [`Event`](derive.Event.md "derive laravel::event::Event") derive, the [`#[listener]`](attr.listener.md "attr laravel::event::listener") attribute, the [`Dispatcher`](struct.Dispatcher.md "struct laravel::event::Dispatcher") that holds listeners, and the [`dispatch`](fn.dispatch.md "fn laravel::event::dispatch") and [`dispatch_background`](fn.dispatch_background.md "fn laravel::event::dispatch_background") functions. To learn more, check out the [events guide](../../manual/events.md).

Applications discover the `#[listener]` functions in the `app` crate automatically. Register other listeners with [`ApplicationBuilder::with_events`](../foundation/struct.ApplicationBuilder.md#method.with_events "method laravel::foundation::ApplicationBuilder::with_events"). Dispatching an event awaits its listeners in registration order and returns the first failure. Inside a database transaction, the listeners wait for the transaction to commit, unless the event is marked [`#[event(at_dispatch)]`](derive.Event.md "derive laravel::event::Event") or the listener is registered with [`Dispatcher::listen_at_dispatch`](struct.Dispatcher.md#method.listen_at_dispatch "method laravel::event::Dispatcher::listen_at_dispatch").

``` rust
use laravel::Application;
use laravel::event::Event;

#[derive(Event)]
struct OrderPlaced {
    id: u64,
}

async fn send_receipt(event: Event<OrderPlaced>) {
    assert_eq!(event.id, 42);
}

let app = Application::configure()
    .replace_env(laravel::config::Env::default())
    .with_events(|events, _| {
        events.listen(send_receipt);
    })
    .create();

app.scope(async || OrderPlaced { id: 42 }.dispatch().await)
    .await
    .unwrap();
```

<a id="structs"></a>

## Structs

[Dispatcher](struct.Dispatcher.md)  
The application’s event listeners, registered during setup and read-only after boot.

[Event](struct.Event.md)  
A read-only handle to an event shared by every listener of one dispatch.

[EventFake](struct.EventFake.md)  
An active event fake and its typed dispatch assertions.

[Queued](struct.Queued.md)  
The job that a [queued listener](trait.QueuedListener.md "trait laravel::event::QueuedListener") pushes, which holds the event until a worker runs the listener.

<a id="traits"></a>

## Traits

[Listener](trait.Listener.md)  
An async function or closure that takes an [`Event<E>`](struct.Event.md "struct laravel::event::Event") and injected services.

[QueuedListener](trait.QueuedListener.md)  
A listener that a queue worker runs, instead of the dispatch that raised its event.

<a id="functions"></a>

## Functions

[dispatch](fn.dispatch.md)  
Dispatch an event and await its listeners in registration order.

[dispatch_background](fn.dispatch_background.md)  
Dispatch an event in a background task, without waiting for its listeners.

[fake](fn.fake.md)  
Record this application’s events without broadcasting them or running their listeners.

<a id="attributes"></a>

## Attribute Macros

[listener](attr.listener.md)  
Mark an async function as an event listener.

<a id="derives"></a>

## Derive Macros

[Event](derive.Event.md)  
Give an event type `dispatch` and `dispatch_background` methods.
