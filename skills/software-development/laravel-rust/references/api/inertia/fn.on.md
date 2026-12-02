> Laravel Rust 0.1.4 · `laravel::inertia::on` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.on.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#596)

[laravel](../index.md)::[inertia](index.md)

# Function on 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#596)

``` rust
pub fn on<E>(event: &E) -> Result<Vec<LiveListener>, Error>where
    E: Broadcast,
```

Returns the listeners for a broadcast event, for a [live](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.live "method laravel::inertia::Prop::live") prop. There is one listener on each of the event’s channels, for the event’s broadcast name. `on` doesn’t dispatch the event or call `broadcast_when`.

Props that listen for the same event refresh together, in one request. A live prop may also be deferred, optional, once, or always. The page lists the prop’s listeners even when the response leaves the prop out, and the client refreshes an optional live prop only after the page has loaded it.

``` rust
use laravel::event::Event;
use laravel::inertia::{self, Page, props};
use laravel::routing::Params;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}", name = "order.updated"))]
pub struct OrderUpdated {
    pub order_id: u64,
}

pub async fn show(Params(order_id): Params<u64>) -> laravel::Result<Page> {
    Ok(inertia::render(
        "Orders/Show",
        props! {
            order => inertia::lazy(async move || order_id).live(inertia::on(&OrderUpdated { order_id })?),
        },
    ))
}
```

<a id="errors"></a>

## [§](#errors)Errors

Fails when the event’s [`broadcast_on`](../broadcast/trait.Broadcast.md#tymethod.broadcast_on "method laravel::broadcast::Broadcast::broadcast_on") fails, or when the event broadcasts on no channels.
