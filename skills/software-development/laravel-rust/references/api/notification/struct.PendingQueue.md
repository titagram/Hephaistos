> Laravel Rust 0.1.4 · `laravel::notification::PendingQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.PendingQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#660)

[laravel](../index.md)::[notification](index.md)

# Struct PendingQueue 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#660)

``` rust
pub struct PendingQueue<'a, N, T> { /* private fields */ }
```

A notification that is queued when you await it.

[`PendingNotification::queue`](struct.PendingNotification.md#method.queue "method laravel::notification::PendingNotification::queue") returns it and describes the delivery jobs. Before you await it, you may choose the queue connection, the queue, and a delay.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#667)

### impl\<N, T\> [PendingQueue](struct.PendingQueue.md)\<'\_, N, T\>

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#672)

#### `pub fn on_connection( self, connection: impl Into<String>, ) -> PendingQueue<'_, N, T>`

Dispatch the delivery jobs to this queue connection.

Without this method, email uses `MAIL_QUEUE_CONNECTION`, text messages use `SMS_QUEUE_CONNECTION`, and Slack and package channels use the default connection.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#681)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingQueue<'_, N, T>`

Dispatch the delivery jobs to this queue.

Without this method, email uses `MAIL_QUEUE`, text messages use `SMS_QUEUE`, and Slack and package channels use the connection’s default queue.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#687)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingQueue<'_, N, T>`

Delay the send by a span, such as `5.minutes()`, or until a timestamp.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#725)

### impl\<N, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingQueue](struct.PendingQueue.md)\<'\_, N, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#726)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#693)

### impl\<'a, N, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingQueue](struct.PendingQueue.md)\<'a, N, T\>

where N: [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [Notification](trait.Notification.md)\<N\>,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#694)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#695)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingQueue<'a, N, T> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#697)

#### `fn into_future(self) -> <PendingQueue<'a, N, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
