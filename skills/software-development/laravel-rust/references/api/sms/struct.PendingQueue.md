> Laravel Rust 0.1.4 · `laravel::sms::PendingQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.PendingQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#154)

[laravel](../index.md)::[sms](index.md)

# Struct PendingQueue 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#154)

``` rust
pub struct PendingQueue { /* private fields */ }
```

A text message that is queued when you await it.

[`PendingSms::queue`](struct.PendingSms.md#method.queue "method laravel::sms::PendingSms::queue") returns it and describes the delivery job. Before you await it, you may choose the queue connection, the queue, and a delay.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#161)

### `impl PendingQueue`

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#163)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingQueue`

Dispatch the delivery job to this queue connection instead of `SMS_QUEUE_CONNECTION`.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#169)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingQueue`

Dispatch the delivery job to this queue instead of `SMS_QUEUE`.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#175)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingQueue`

Delay the send by a span, such as `5.minutes()`, or until a timestamp.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#153)

### `impl Debug for PendingQueue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#153)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#181)

### `impl IntoFuture for PendingQueue`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#182)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#183)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingQueue as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#185)

#### `fn into_future(self) -> <PendingQueue as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
