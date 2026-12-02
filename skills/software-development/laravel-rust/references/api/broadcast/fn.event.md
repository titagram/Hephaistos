> Laravel Rust 0.1.4 · `laravel::broadcast::event` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/fn.event.html)

[laravel](../index.md)::[broadcast](index.md)

# Function event 



``` rust
pub fn event<E>(event: E) -> PendingBroadcast<E>where
    E: Broadcast,
```

Dispatch a broadcast event with options, such as leaving out the browser that sent the request.

Await the returned [`PendingBroadcast`](struct.PendingBroadcast.md "struct laravel::broadcast::PendingBroadcast") to dispatch the event the way [`event::dispatch`](../event/fn.dispatch.md "fn laravel::event::dispatch") does, including its listeners. Dropping the `PendingBroadcast` without awaiting it dispatches nothing.

``` rust
use laravel::{broadcast, event::Event};

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
struct OrderShipped {
    pub order_id: u64,
}

broadcast::event(OrderShipped { order_id: 42 }).to_others().await?;
```

<a id="panics"></a>

## [§](#panics)Panics

Awaiting the returned `PendingBroadcast` panics outside an application context.
