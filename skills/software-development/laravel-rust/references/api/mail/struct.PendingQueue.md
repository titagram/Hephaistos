> Laravel Rust 0.1.4 · `laravel::mail::PendingQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.PendingQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#269)

[laravel](../index.md)::[mail](index.md)

# Struct PendingQueue 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#269)

``` rust
pub struct PendingQueue<M> { /* private fields */ }
```

A mailable that is queued when you await it.

[`PendingMail::queue`](struct.PendingMail.md#method.queue "method laravel::mail::PendingMail::queue") returns it and describes the delivery job. Before you await it, you may choose the queue connection, the queue, and a delay.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingQueue%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#276)

### impl\<M\> [PendingQueue](struct.PendingQueue.md)\<M\>

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#278)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingQueue<M>`

Dispatch the delivery job to this queue connection instead of `MAIL_QUEUE_CONNECTION`.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#284)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingQueue<M>`

Dispatch the delivery job to this queue instead of `MAIL_QUEUE`.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#290)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingQueue<M>`

Delay the send by a span, such as `10.minutes()`, or until a timestamp.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingQueue%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#296)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingQueue](struct.PendingQueue.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#297)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingQueue%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#306)

### impl\<M\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingQueue](struct.PendingQueue.md)\<M\>

where M: [Mailable](trait.Mailable.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#307)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#308)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingQueue<M> as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#310)

#### `fn into_future(self) -> <PendingQueue<M> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
