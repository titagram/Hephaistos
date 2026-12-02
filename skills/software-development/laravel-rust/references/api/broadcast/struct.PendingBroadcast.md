> Laravel Rust 0.1.4 · `laravel::broadcast::PendingBroadcast` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.PendingBroadcast.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#70)

[laravel](../index.md)::[broadcast](index.md)

# Struct PendingBroadcast 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#70)

``` rust
pub struct PendingBroadcast<E> { /* private fields */ }
```

A broadcast event’s pending dispatch, which [`event`](fn.event.md "fn laravel::broadcast::event") returns.

Set its options, then await it to dispatch the event. Awaiting fails when a socket ID to leave out is malformed, and otherwise fails in the same cases as the event’s dispatch.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingBroadcast%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#87)

### impl\<E\> [PendingBroadcast](struct.PendingBroadcast.md)\<E\>

where E: [Broadcast](trait.Broadcast.md),

<a id="method.to_others"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#93)

#### `pub fn to_others(self) -> PendingBroadcast<E>`

Leave out the browser tab that sent the current request.

The request’s `X-Socket-ID` header names the tab. The user’s other tabs still receive the broadcast. When the request has no such header, no socket is left out. A malformed header fails the dispatch with a `400` response.

<a id="method.except_socket"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#102)

#### `pub fn except_socket(self, socket: impl Into<String>) -> PendingBroadcast<E>`

Leave out one socket by its ID, such as `123.456`.

Unlike [`to_others`](#method.to_others "method laravel::broadcast::PendingBroadcast::to_others"), this method also works outside a request. An ID that doesn’t have the form `digits.digits` fails the dispatch.

<a id="method.via"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#111)

#### `pub fn via(self, connection: impl Into<String>) -> PendingBroadcast<E>`

Publish through this broadcast connection instead of the default one.

To choose the queue connection for the delivery job, use [`on_connection`](#method.on_connection "method laravel::broadcast::PendingBroadcast::on_connection").

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#120)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingBroadcast<E>`

Push the delivery job to this queue connection.

Defaults to `config.broadcasting.queue_connection`, or to the default queue connection when that isn’t set.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#129)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingBroadcast<E>`

Push the delivery job to this queue.

Defaults to `config.broadcasting.queue`, or to the connection’s default queue when that isn’t set.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingBroadcast%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#77)

### impl\<E\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingBroadcast](struct.PendingBroadcast.md)\<E\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast.rs#78)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingBroadcast%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/broadcast.rs#11)

### impl\<E\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingBroadcast](struct.PendingBroadcast.md)\<E\>

where E: [Broadcast](trait.Broadcast.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/broadcast.rs#12)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/broadcast.rs#13)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingBroadcast<E> as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/broadcast.rs#15)

#### `fn into_future(self) -> <PendingBroadcast<E> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
