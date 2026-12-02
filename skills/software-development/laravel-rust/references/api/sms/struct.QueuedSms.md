> Laravel Rust 0.1.4 · `laravel::sms::QueuedSms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.QueuedSms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#183)

[laravel](../index.md)::[sms](index.md)

# Struct QueuedSms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#183)

``` rust
pub struct QueuedSms { /* private fields */ }
```

A queued message that [`SmsFake`](struct.SmsFake.md "struct laravel::sms::SmsFake") recorded.

`QueuedSms` holds the queue connection, queue, and delay that the delivery job would have used, and dereferences to the [`Sms`](struct.Sms.md "struct laravel::sms::Sms").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-QueuedSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#190)

### `impl QueuedSms`

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#205)

#### `pub fn connection(&self) -> &str`

The queue connection.

This is the connection given to `on_connection`, or else `SMS_QUEUE_CONNECTION`, or else the default connection.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#214)

#### `pub fn queue(&self) -> &str`

The queue.

This is the queue given to `on_queue`, or else `SMS_QUEUE`, or else the connection’s default queue.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#222)

#### `pub fn delay(&self) -> ExactDuration`

How long the delivery job waits before sending, measured from when it was queued.

You may compare it with a span or a duration, as in `sms.delay() == 5.minutes()`.

<a id="deref-methods-Sms"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Sms](struct.Sms.md)\>

<a id="deref-methods-Sms-1"></a>

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#193)

#### `pub fn id(&self) -> &str`

The message’s ID, a time-ordered UUID that stays the same across a queued message’s retries.

The `telnyx` sender sends the ID as the request’s idempotency key.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#203)

#### `pub fn from(&self) -> Option<&str>`

The number or sender ID that the message comes from.

This is the message’s own `from`, or else the sender’s `from` setting, or else `SMS_FROM`. Returns `None` when the provider picks the sender itself, such as with a Telnyx messaging profile.

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#209)

#### `pub fn to(&self) -> &PhoneNumber`

The recipient, in E.164 form.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#215)

#### `pub fn text(&self) -> &str`

The message’s text.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-QueuedSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#182)

### `impl Clone for QueuedSms`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#182)

#### `fn clone(&self) -> QueuedSms`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-QueuedSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#182)

### `impl Debug for QueuedSms`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#182)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-QueuedSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#227)

### `impl Deref for QueuedSms`

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#228)

#### `type Target = Sms`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#230)

#### `fn deref(&self) -> &Sms`

Dereferences the value.
