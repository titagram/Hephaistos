> Laravel Rust 0.1.4 · `laravel::sms::Message` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.Message.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#116)

[laravel](../index.md)::[sms](index.md)

# Struct Message 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#116)

``` rust
pub struct Message { /* private fields */ }
```

The text and sender of a text message before Laravel checks it.

`send` and `queue` also accept a `&str` or a `String` in place of a `Message`.

``` rust
use laravel::sms::Message;

let message = Message::new("Your order shipped.").from("+15555550199");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#121)

### `impl Message`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#125)

#### `pub fn new(text: impl Into<String>) -> Message`

Create a message with this text.

Empty text fails the send.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#136)

#### `pub fn from(self, from: impl Into<String>) -> Message`

Send from this number, short code, or alphanumeric sender ID.

This value takes precedence over the sender’s `from` setting and `SMS_FROM`. An empty value or a value with control characters fails the send.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#114)

### `impl Clone for Message`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#114)

#### `fn clone(&self) -> Message`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#114)

### `impl Debug for Message`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#114)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#166)

### `impl From<&str> for Message`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#167)

#### `fn from(text: &str) -> Message`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#172)

### `impl From<String> for Message`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#173)

#### `fn from(text: String) -> Message`

Converts to this type from the input type.
