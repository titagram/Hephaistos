> Laravel Rust 0.1.4 · `laravel::broadcast::PendingChannel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.PendingChannel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#57)

[laravel](../index.md)::[broadcast](index.md)

# Struct PendingChannel 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#57)

``` rust
pub struct PendingChannel { /* private fields */ }
```

A channel to send a message on, which [`public`](fn.public.md "fn laravel::broadcast::public"), [`private`](fn.private.md "fn laravel::broadcast::private"), and [`presence`](fn.presence.md "fn laravel::broadcast::presence") return.

Call [`send`](#method.send "method laravel::broadcast::PendingChannel::send") or [`send_now`](#method.send_now "method laravel::broadcast::PendingChannel::send_now"), then set options on the returned [`PendingSend`](struct.PendingSend.md "struct laravel::broadcast::PendingSend") and await it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#62)

### `impl PendingChannel`

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#85)

#### `pub fn send<'a, P>( self, name: impl Into<String>, payload: P, ) -> PendingSend<'a, P>`

where P: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'a,

Send a message through a queued delivery job, the same way broadcast events are sent.

Subscribers listen for `name` and receive `payload`, which must serialize to a JSON object. The payload is serialized when the send is awaited.

<a id="errors"></a>

##### [§](#errors)Errors

Awaiting the send fails when the channel name, the event name, or a socket to leave out is invalid, when the payload isn’t a JSON object, when the broadcast connection isn’t configured, or when the job can’t be queued.

<a id="panics"></a>

##### [§](#panics)Panics

Awaiting the send panics outside an application context.

<a id="method.send_now"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#111)

#### `pub fn send_now<'a, P>( self, name: impl Into<String>, payload: P, ) -> PendingSend<'a, P>`

where P: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'a,

Publish a message immediately, without a queued delivery job.

This method works like [`send`](#method.send "method laravel::broadcast::PendingChannel::send"), except that it skips the queue. Inside a database transaction, it publishes the message without waiting for the commit.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Awaiting the send fails in the same cases as [`send`](#method.send "method laravel::broadcast::PendingChannel::send"), and also when publishing fails, such as when Reverb is unreachable.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Awaiting the send panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#55)

### `impl Debug for PendingChannel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#55)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
