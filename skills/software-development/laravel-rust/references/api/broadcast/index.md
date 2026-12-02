> Laravel Rust 0.1.4 · `laravel::broadcast` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/broadcast.rs#1)

[laravel](../index.md)

# Module broadcast 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/broadcast.rs#1)

Send your application’s events to the browser over WebSockets, so a page updates when an order ships or a teammate joins a room.

An event with `#[event(broadcast(..))]` publishes its `pub` fields to the channels it names, through a [Reverb](https://reverb.laravel.com) server, each time you dispatch it. Use `#[event(broadcast)]` and implement [`Broadcast`](trait.Broadcast.md "trait laravel::broadcast::Broadcast") when the channels or the payload need code. [`event`](fn.event.md "fn laravel::broadcast::event") dispatches with options such as [`to_others`](struct.PendingBroadcast.md#method.to_others "method laravel::broadcast::PendingBroadcast::to_others"). [`public`](fn.public.md "fn laravel::broadcast::public"), [`private`](fn.private.md "fn laravel::broadcast::private"), and [`presence`](fn.presence.md "fn laravel::broadcast::presence") publish a message that isn’t an event. [`Channels`](struct.Channels.md "struct laravel::broadcast::Channels") authorizes subscriptions to private and presence channels, and [`fake`](fn.fake.md "fn laravel::broadcast::fake") records broadcasts in tests.

``` rust
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast(private = "orders.{order_id}"))]
pub struct OrderShipped {
    pub order_id: i64,
    pub tracking_number: String,
}

OrderShipped { order_id: 42, tracking_number: "TRACK-123".into() }.dispatch().await?;
```

To learn how to configure broadcasting, authorize channels, and receive broadcasts with Echo, check out the [broadcasting guide](../../manual/broadcasting.md).

<a id="delivery"></a>

## [§](#delivery)Delivery

A dispatch publishes through a queued delivery job, unless the attribute says `immediately`. Laravel prepares and queues the broadcast before the event’s listeners run, and an error in either step stops the dispatch. Inside a database transaction, they wait for the commit, after the event’s `at_dispatch` listeners. A later listener failure doesn’t undo a delivery job the queue already accepted. The dispatcher evaluates the event’s condition, channels, name, and payload once, and stores them in the delivery job, so every attempt publishes the same values. Credentials come from the worker’s configuration. Delivery jobs allow three attempts, with one-second and five-second backoffs, and store the payload in queue storage. If Reverb refuses a broadcast with a `4xx` status other than `408`, `409`, or `429`, such as a `401` for a wrong secret, the job fails without another attempt. The `sync` queue connection publishes in the dispatching process. The `log` and `discard` connections follow the same queue and transaction rules, and issue no subscription grants.

With `dispatch_background`, Laravel reports broadcast errors rather than returning them, and a background event isn’t durable until its delivery job reaches the queue. A process failure between a database commit and queue submission can lose a broadcast. If a request times out after Reverb accepts it, a retry can deliver the event twice. Publishing to more than 100 channels uses several requests, so a failed later request leaves earlier channels delivered. Concurrent workers can deliver events out of order, so include a revision in the payload when subscribers need to reject stale updates.

Channel names allow ASCII letters, digits, and `_ - = @ , . ;`, and the full name, prefix included, may be up to 200 bytes. Event names may be up to 200 bytes and can’t start with the reserved `pusher:` prefix. A placeholder in `#[event(broadcast(..))]` names a field, formats it with `Display`, and may name a private field. Broadcast events are structs with named fields, or unit structs, without generic parameters.

<a id="structs"></a>

## Structs

[BroadcastFake](struct.BroadcastFake.md)  
The broadcasts recorded since [`fake()`](fn.fake.md "fn laravel::broadcast::fake") returned this handle, with assertions by event type or name.

[Broadcasted](struct.Broadcasted.md)  
A broadcast that a [`BroadcastFake`](struct.BroadcastFake.md "struct laravel::broadcast::BroadcastFake") recorded.

[Channel](struct.Channel.md)  
A channel to broadcast on. The constructors take the name without its `private-` or `presence-` prefix, such as `orders.42`.

[Channels](struct.Channels.md)  
The handlers that decide who may subscribe to private and presence channels.

[Member](struct.Member.md)  
A presence channel subscriber’s identity: an ID, plus information that the channel’s other subscribers see. A [`Channels::presence`](struct.Channels.md#method.presence "method laravel::broadcast::Channels::presence") handler returns it.

[PendingBroadcast](struct.PendingBroadcast.md)  
A broadcast event’s pending dispatch, which [`event`](fn.event.md "fn laravel::broadcast::event") returns.

[PendingChannel](struct.PendingChannel.md)  
A channel to send a message on, which [`public`](fn.public.md "fn laravel::broadcast::public"), [`private`](fn.private.md "fn laravel::broadcast::private"), and [`presence`](fn.presence.md "fn laravel::broadcast::presence") return.

[PendingSend](struct.PendingSend.md)  
A message on its way to a channel, which [`PendingChannel::send`](struct.PendingChannel.md#method.send "method laravel::broadcast::PendingChannel::send") and [`PendingChannel::send_now`](struct.PendingChannel.md#method.send_now "method laravel::broadcast::PendingChannel::send_now") return.

<a id="enums"></a>

## Enums

[ChannelKind](enum.ChannelKind.md)  
Who may subscribe to a [`Channel`](struct.Channel.md "struct laravel::broadcast::Channel").

<a id="traits"></a>

## Traits

[Broadcast](trait.Broadcast.md)  
The channels, name, and payload an event broadcasts with.

<a id="functions"></a>

## Functions

[event](fn.event.md)  
Dispatch a broadcast event with options, such as leaving out the browser that sent the request.

[fake](fn.fake.md)  
Record broadcasts in a test instead of queueing them or publishing to Reverb.

[presence](fn.presence.md)  
Choose a presence channel to send a message that isn’t an event.

[private](fn.private.md)  
Choose a private channel to send a message that isn’t an event.

[public](fn.public.md)  
Choose a public channel to send a message that isn’t an event, such as an export’s progress.
