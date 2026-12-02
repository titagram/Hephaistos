> Laravel Rust 0.1.4 · `laravel::notification::SentNotification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.SentNotification.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#279)

[laravel](../index.md)::[notification](index.md)

# Struct SentNotification 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#279)

``` rust
pub struct SentNotification<T> { /* private fields */ }
```

A notification that [`NotificationFake`](struct.NotificationFake.md "struct laravel::notification::NotificationFake") recorded for one notifiable.

It holds the notification and the message that each channel built.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SentNotification%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#308)

### impl\<T\> [SentNotification](struct.SentNotification.md)\<T\>

<a id="method.notification"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#311)

#### `pub fn notification(&self) -> &T`

The notification, as it was when sent.

<a id="method.mail"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#317)

#### `pub fn mail(&self) -> Option<&Email>`

The email, or `None` when the notifiable didn’t receive the mail channel.

<a id="method.mailable"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#326)

#### `pub fn mailable<M>(&self) -> Option<&M>`

where M: [Mailable](../mail/trait.Mailable.md),

The mailable that built the email, as in `sent.mailable::<InvoicePaidEmail>()`.

Returns `None` when the notifiable didn’t receive the mail channel, or when the notification’s `mail` method didn’t return an `M`.

<a id="method.sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#335)

#### `pub const fn sms(&self) -> Option<&Sms>`

The text message, or `None` when the notifiable didn’t receive the SMS channel.

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#343)

#### `pub fn message<C>(&self) -> Option<&<C as Channel>::Message>`

where C: [Channel](trait.Channel.md),

The message on a package channel, as in `sent.message::<Slack>()`.

Returns `None` when the notifiable didn’t receive the channel.

<a id="method.queued"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#353)

#### `pub const fn queued(&self) -> bool`

Whether the notification was queued instead of sent right away.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SentNotification%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#358)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [SentNotification](struct.SentNotification.md)\<T\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#359)

#### `fn clone(&self) -> SentNotification<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SentNotification%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#278)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [SentNotification](struct.SentNotification.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#278)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
