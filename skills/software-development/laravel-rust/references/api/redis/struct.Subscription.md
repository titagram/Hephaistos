> Laravel Rust 0.1.4 · `laravel::redis::Subscription` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.Subscription.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#23)

[laravel](../index.md)::[redis](index.md)

# Struct Subscription 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#23)

``` rust
pub struct Subscription(/* private fields */);
```

The [messages](struct.Message.md "struct laravel::redis::Message") of a subscription, as a [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream"). The subscription has its own connection, and dropping the subscription closes that connection.

When the connection is lost, the subscription reconnects and subscribes again. It retries for up to 30 seconds, waiting longer between attempts up to 5 seconds, and logs a warning for each attempt. Messages published while it’s reconnecting are lost. If it can’t reconnect in time, the stream ends.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Subscription"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#117)

### `impl Debug for Subscription`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#118)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Stream-for-Subscription"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#109)

### `impl Stream for Subscription`

<a id="associatedtype.Item"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#110)

#### `type Item = Message`

Values yielded by the stream.

<a id="method.poll_next"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/subscription.rs#112)

#### `fn poll_next( self: Pin<&mut Subscription>, cx: &mut Context<'_>, ) -> Poll<Option<Message>>`

Attempt to pull out the next value of this stream, registering the current task for wakeup if the value is not yet available, and returning `None` if the stream is exhausted. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#tymethod.poll_next)

<a id="method.size_hint"></a>

[Source](https://docs.rs/futures-core/0.3.34/x86_64-unknown-linux-gnu/src/futures_core/stream.rs.html#105)

#### `fn size_hint(&self) -> (usize, Option<usize>)`

Returns the bounds on the remaining length of the stream. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#method.size_hint)
