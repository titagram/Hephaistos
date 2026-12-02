> Laravel Rust 0.1.4 · `laravel::notification::PendingNotification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.PendingNotification.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#520)

[laravel](../index.md)::[notification](index.md)

# Struct PendingNotification 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#520)

``` rust
pub struct PendingNotification<'a, N> { /* private fields */ }
```

The notifiables of a notification that is waiting to be sent.

Start one with [`to`](fn.to.md "fn laravel::notification::to").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#524)

### impl\<'a, N\> [PendingNotification](struct.PendingNotification.md)\<'a, N\>

where N: [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#546)

#### `pub fn send<T>(self, notification: T) -> PendingSend<'a, N, T>`

where T: [Notification](trait.Notification.md)\<N\>,

Send the notification now and wait for each provider to accept each message.

Awaiting the returned [`PendingSend`](struct.PendingSend.md "struct laravel::notification::PendingSend") picks each notifiable’s channels and builds every message before it sends any. If one message fails to build, nothing is sent. A text message to an invalid number counts as a message that fails to build.

Email goes through the default mailer and text messages go through the default SMS sender, one message after another. If a provider rejects a message, the send stops and returns the provider’s error, and the messages before it stay sent. The send doesn’t wait for a database transaction to commit. If you drop the `PendingSend` without awaiting it, nothing is sent.

<a id="errors"></a>

##### [§](#errors)Errors

Awaiting fails when a message can’t be built or rendered, a channel’s [`check`](trait.Channel.md#method.check "associated function laravel::notification::Channel::check") rejects a message, or a provider fails or refuses a message.

<a id="panics"></a>

##### [§](#panics)Panics

Awaiting panics outside an application context.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#596)

#### `pub fn queue<T>(self, notification: T) -> PendingQueue<'a, N, T>`

where T: [Notification](trait.Notification.md)\<N\>,

Queue the notification for a worker to send, with retries when a provider fails.

``` rust
use laravel::mail::{Address, Message};
use laravel::notification::{self, Mail, Notification, ReceivesMail, ToMail};
use laravel::time::ToSpan;

notification::to(&team)
    .queue(Deployed)
    .delay(5.minutes())
    .on_queue("notifications")
    .await?;
```

Awaiting the returned [`PendingQueue`](struct.PendingQueue.md "struct laravel::notification::PendingQueue") builds every message before it dispatches any. It then queues one delivery job for each notifiable and channel, as [`mail::PendingMail::queue`](../mail/struct.PendingMail.md#method.queue "method laravel::mail::PendingMail::queue") and [`sms::PendingSms::queue`](../sms/struct.PendingSms.md#method.queue "method laravel::sms::PendingSms::queue") do. Each job waits for the current database transaction to commit.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Awaiting fails when a message can’t be built or rendered, a channel’s [`check`](trait.Channel.md#method.check "associated function laravel::notification::Channel::check") rejects a message, a queue connection isn’t defined, the application has no key, or a job can’t be dispatched. Jobs dispatched before the failure stay queued.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Awaiting panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#606)

### impl\<N\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingNotification](struct.PendingNotification.md)\<'\_, N\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#607)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
