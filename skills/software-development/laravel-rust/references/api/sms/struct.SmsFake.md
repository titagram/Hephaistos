> Laravel Rust 0.1.4 · `laravel::sms::SmsFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.SmsFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#47)

[laravel](../index.md)::[sms](index.md)

# Struct SmsFake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#47)

``` rust
pub struct SmsFake { /* private fields */ }
```

The text messages that [`fake()`](fn.fake.md "fn laravel::sms::fake") recorded, with assertions.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SmsFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#51)

### `impl SmsFake`

<a id="method.sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#53)

#### `pub fn sent(&self) -> Vec<Sms>`

The messages sent with `send`, in order.

<a id="method.queued"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#67)

#### `pub fn queued(&self) -> Vec<QueuedSms>`

The messages queued with `queue`, in order.

Each [`QueuedSms`](struct.QueuedSms.md "struct laravel::sms::QueuedSms") holds the queue it went to.

<a id="method.assert_sent_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#84)

#### `pub fn assert_sent_where(&self, predicate: impl Fn(&Sms) -> bool) -> &SmsFake`

Assert that a sent message matches the predicate.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when no sent message matches, listing what the fake recorded.

<a id="method.assert_sent_times"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#99)

#### `pub fn assert_sent_times(&self, expected: usize) -> &SmsFake`

Assert that exactly this many messages were sent.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the count differs, listing what the fake recorded.

<a id="method.assert_queued_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#118)

#### `pub fn assert_queued_where( &self, predicate: impl Fn(&QueuedSms) -> bool, ) -> &SmsFake`

Assert that a queued message matches the predicate.

The predicate reads the message and the queue it went to, as in `|sms| sms.to() == "+15555550123" && sms.queue() == "sms"`.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when no queued message matches, listing what the fake recorded.

<a id="method.assert_queued_times"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#133)

#### `pub fn assert_queued_times(&self, expected: usize) -> &SmsFake`

Assert that exactly this many messages were queued.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the count differs, listing what the fake recorded.

<a id="method.assert_nothing_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#149)

#### `pub fn assert_nothing_sent(&self) -> &SmsFake`

Assert that no message was sent or queued.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when any message was sent or queued, listing what the fake recorded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-SmsFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#170)

### `impl Debug for SmsFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#171)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
