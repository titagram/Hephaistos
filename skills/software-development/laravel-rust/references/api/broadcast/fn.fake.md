> Laravel Rust 0.1.4 · `laravel::broadcast::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#62)

[laravel](../index.md)::[broadcast](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#62)

``` rust
pub fn fake() -> BroadcastFake
```

Record broadcasts in a test instead of queueing them or publishing to Reverb.

The event’s listeners still run. The fake records a queued broadcast at the moment it would be queued, which inside a database transaction is when the transaction commits. It records a broadcast that publishes immediately as soon as the broadcast is sent. Every request and scope of this application shares the fake, and other applications don’t see it. Dropping the returned [`BroadcastFake`](struct.BroadcastFake.md "struct laravel::broadcast::BroadcastFake") stops recording and restores any fake that was active before.

``` rust
use laravel::broadcast;
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
pub struct OrderShipped {
    pub order_id: i64,
}

let broadcasts = broadcast::fake();

OrderShipped { order_id: 42 }.dispatch().await?;

broadcasts.assert_broadcasted_where::<OrderShipped>(|broadcast| {
    broadcast.channels == ["private-orders.42"]
});
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
