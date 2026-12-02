> Laravel Rust 0.1.4 · `laravel::redis::Message` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/redis/struct.Message.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#22)

[laravel](../index.md)::[redis](index.md)

# Struct Message 

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#22)

``` rust
pub struct Message { /* private fields */ }
```

A message received on a [subscription](struct.Connection.md#method.subscribe "method laravel::redis::Connection::subscribe").

``` rust
use laravel::stream::StreamExt;
use laravel::redis;

let mut messages = redis::default_connection()?.subscribe("orders").await?;
while let Some(message) = messages.next().await {
    let order: OrderShipped = message.json()?;
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#28)

### `impl Message`

<a id="method.channel"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#30)

#### `pub fn channel(&self) -> &str`

The channel the message was published on.

<a id="method.pattern"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#35)

#### `pub fn pattern(&self) -> Option<&str>`

The pattern that matched the channel, for a [pattern subscription](struct.Connection.md#method.psubscribe "method laravel::redis::Connection::psubscribe").

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#40)

#### `pub fn body(&self) -> &[u8] ⓘ`

The message as it was published.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#45)

#### `pub fn text(&self) -> Cow<'_, str>`

The message as text, replacing invalid UTF-8 with `�`.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#55)

#### `pub fn json<T>(&self) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

Deserialize the message from JSON, as [`publish`](struct.Connection.md#method.publish "method laravel::redis::Connection::publish") sends structs and collections. `publish` sends a string as it is, not as JSON, so read a string with [`text`](#method.text "method laravel::redis::Message::text").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the message isn’t JSON, or doesn’t match `T`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#21)

### `impl Clone for Message`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#21)

#### `fn clone(&self) -> Message`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#21)

### `impl Debug for Message`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-redis/0.1.4/source/src/redis/message.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
