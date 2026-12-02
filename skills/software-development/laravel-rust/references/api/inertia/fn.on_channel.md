> Laravel Rust 0.1.4 · `laravel::inertia::on_channel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.on_channel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#635)

[laravel](../index.md)::[inertia](index.md)

# Function on_channel 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#635)

``` rust
pub fn on_channel<E>(channel: Channel) -> Vec<LiveListener>where
    E: Broadcast,
```

Returns the listener for a broadcast event on `channel`, for a [live](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.live "method laravel::inertia::Prop::live") prop, without needing an instance of the event.

The listener uses the event’s derived name, which is the derive’s `name` or else the struct name. For an event that implements `broadcast_as` itself, use [`on`](fn.on.md "fn laravel::inertia::on") instead.

``` rust
use laravel::broadcast::Channel;
use laravel::event::Event;
use laravel::inertia::{self, Props, props};

#[derive(Event)]
#[event(broadcast(private = "orders", name = "order.updated"))]
pub struct OrderUpdated;

fn props() -> laravel::Result<Props> {
    Ok(props! {
        metrics => inertia::defer(async || 42).live(inertia::on_channel::<OrderUpdated>(Channel::private("orders")?)),
    })
}
```
