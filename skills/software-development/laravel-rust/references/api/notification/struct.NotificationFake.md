> Laravel Rust 0.1.4 · `laravel::notification::NotificationFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.NotificationFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#64)

[laravel](../index.md)::[notification](index.md)

# Struct NotificationFake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#64)

``` rust
pub struct NotificationFake { /* private fields */ }
```

The notifications that [`fake()`](fn.fake.md "fn laravel::notification::fake") recorded, with assertions by notification type.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-NotificationFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#68)

### `impl NotificationFake`

<a id="method.sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#73)

#### `pub fn sent<T>(&self) -> Vec<SentNotification<T>>`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

The notifications of this type, one for each notifiable, in order.

The list includes both sent and queued notifications. [`SentNotification::queued`](struct.SentNotification.md#method.queued "method laravel::notification::SentNotification::queued") tells them apart.

<a id="method.assert_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#98)

#### `pub fn assert_sent<T>(&self) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that a notification of this type was sent or queued at least once.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when no notification of this type was sent or queued, listing what the fake recorded.

<a id="method.assert_sent_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#108)

#### `pub fn assert_sent_where<T>( &self, predicate: impl Fn(&SentNotification<T>) -> bool, ) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that a notification of this type, for one notifiable, matches the predicate.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when none matches, listing what the fake recorded.

<a id="method.assert_sent_to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#153)

#### `pub fn assert_sent_to<T>( &self, notifiable: &impl NotifiedBy<T>, ) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that a notification of this type was sent or queued to this notifiable.

``` rust
let notifications = notification::fake();

notification::to(&taylor).send(Deployed).await?;

notifications.assert_sent_to::<Deployed>(&taylor);
```

The fake recognizes the notifiable by its mail address, phone number, Slack route, and package routes for each channel the notification lists. Two notifiables that return the same values count as one notifiable.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when no notification of this type reached the notifiable, listing what the fake recorded.

<a id="method.assert_sent_to_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#167)

#### `pub fn assert_sent_to_where<T>( &self, notifiable: &impl NotifiedBy<T>, predicate: impl Fn(&SentNotification<T>) -> bool, ) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that a notification of this type, sent or queued to this notifiable, matches the predicate.

For example, the predicate may be `|sent| sent.notification().invoice_id == 42 && sent.sms().is_none()`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when none matches, listing what the fake recorded.

<a id="method.assert_not_sent_to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#191)

#### `pub fn assert_not_sent_to<T>( &self, notifiable: &impl NotifiedBy<T>, ) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that no notification of this type was sent or queued to this notifiable.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when a notification of this type reached the notifiable, listing what the fake recorded.

<a id="method.assert_sent_times"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#208)

#### `pub fn assert_sent_times<T>(&self, expected: usize) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that notifications of this type reached exactly this many notifiables.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the count differs, listing what the fake recorded.

<a id="method.assert_not_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#226)

#### `pub fn assert_not_sent<T>(&self) -> &NotificationFake`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that no notification of this type was sent or queued.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when a notification of this type was sent or queued, listing what the fake recorded.

<a id="method.assert_nothing_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#236)

#### `pub fn assert_nothing_sent(&self) -> &NotificationFake`

Assert that no notification was sent or queued.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when any notification was sent or queued, listing what the fake recorded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-NotificationFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#267)

### `impl Debug for NotificationFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#268)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
