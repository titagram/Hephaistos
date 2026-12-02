> Laravel Rust 0.1.4 · `laravel::broadcast::PendingSend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.PendingSend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#127)

[laravel](../index.md)::[broadcast](index.md)

# Struct PendingSend 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#127)

``` rust
pub struct PendingSend<'a, P> { /* private fields */ }
```

A message on its way to a channel, which [`PendingChannel::send`](struct.PendingChannel.md#method.send "method laravel::broadcast::PendingChannel::send") and [`PendingChannel::send_now`](struct.PendingChannel.md#method.send_now "method laravel::broadcast::PendingChannel::send_now") return.

Set its options, then await it to send the message. The message isn’t an event, so no listener runs. A [broadcast fake](fn.fake.md "fn laravel::broadcast::fake") records the message, and [`broadcast_named`](struct.BroadcastFake.md#method.broadcast_named "method laravel::broadcast::BroadcastFake::broadcast_named") finds it by name. Dropping the `PendingSend` without awaiting it sends nothing.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#150)

### impl\<P\> [PendingSend](struct.PendingSend.md)\<'\_, P\>

<a id="method.to_others"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#156)

#### `pub fn to_others(self) -> PendingSend<'_, P>`

Leave out the browser tab that sent the current request.

The request’s `X-Socket-ID` header names the tab. When the request has no such header, no socket is left out. A malformed header fails the send. This method replaces an earlier [`except_socket`](#method.except_socket "method laravel::broadcast::PendingSend::except_socket") call.

<a id="method.except_socket"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#166)

#### `pub fn except_socket(self, socket: impl Into<String>) -> PendingSend<'_, P>`

Leave out one socket by its ID, such as `123.456`.

Unlike [`to_others`](#method.to_others "method laravel::broadcast::PendingSend::to_others"), this method also works outside a request. An ID that doesn’t have the form `digits.digits` fails the send. This method replaces an earlier `to_others` call.

<a id="method.via"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#175)

#### `pub fn via(self, connection: impl Into<String>) -> PendingSend<'_, P>`

Publish through this broadcast connection instead of the default one.

To choose the queue connection for the delivery job, use [`on_connection`](#method.on_connection "method laravel::broadcast::PendingSend::on_connection").

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#181)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingSend<'_, P>`

Push the delivery job to this queue connection. Has no effect on `send_now`.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#187)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingSend<'_, P>`

Push the delivery job to this queue. Has no effect on `send_now`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#138)

### impl\<P\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingSend](struct.PendingSend.md)\<'\_, P\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#139)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#193)

### impl\<'a, P\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingSend](struct.PendingSend.md)\<'a, P\>

where P: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'a,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#194)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#195)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingSend<'a, P> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#197)

#### `fn into_future(self) -> <PendingSend<'a, P> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
