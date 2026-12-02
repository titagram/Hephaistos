> Laravel Rust 0.1.4 · `laravel::mail::MailFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.MailFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#53)

[laravel](../index.md)::[mail](index.md)

# Struct MailFake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#53)

``` rust
pub struct MailFake { /* private fields */ }
```

The email that [`fake()`](fn.fake.md "fn laravel::mail::fake") recorded, with assertions by mailable type.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MailFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#57)

### `impl MailFake`

<a id="method.sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#61)

#### `pub fn sent<M>(&self) -> Vec<SentEmail<M>>`

where M: [Mailable](trait.Mailable.md),

The emails that mailables of this type sent with `send` or `send_background`, in order.

Each [`SentEmail`](struct.SentEmail.md "struct laravel::mail::SentEmail") holds its mailable.

<a id="method.queued"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#73)

#### `pub fn queued<M>(&self) -> Vec<QueuedEmail<M>>`

where M: [Mailable](trait.Mailable.md),

The emails that mailables of this type queued, in order.

Each [`QueuedEmail`](struct.QueuedEmail.md "struct laravel::mail::QueuedEmail") holds its mailable and the queue it went to.

<a id="method.assert_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#98)

#### `pub fn assert_sent<M>(&self) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a mailable of this type was sent at least once.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when none was sent, listing what the fake recorded.

<a id="method.assert_sent_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#112)

#### `pub fn assert_sent_where<M>( &self, predicate: impl Fn(&SentEmail<M>) -> bool, ) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a sent mailable of this type matches the predicate.

The predicate reads the email, and reads the mailable through [`mailable`](struct.SentEmail.md#method.mailable "method laravel::mail::SentEmail::mailable"), as in `|sent| sent.mailable().order_id == 42 && sent.has_to("taylor@laravel.com")`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when no sent email of this type matches, listing what the fake recorded.

<a id="method.assert_sent_times"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#128)

#### `pub fn assert_sent_times<M>(&self, expected: usize) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a mailable of this type was sent exactly this many times.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the count differs, listing what the fake recorded.

<a id="method.assert_queued"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#138)

#### `pub fn assert_queued<M>(&self) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a mailable of this type was queued at least once.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when none was queued, listing what the fake recorded.

<a id="method.assert_queued_where"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#151)

#### `pub fn assert_queued_where<M>( &self, predicate: impl Fn(&QueuedEmail<M>) -> bool, ) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a queued mailable of this type matches the predicate.

The predicate reads the email, its mailable, and the queue it went to, as in `|queued| queued.mailable().order_id == 42 && queued.queue() == "mail"`.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when no queued email of this type matches, listing what the fake recorded.

<a id="method.assert_queued_times"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#167)

#### `pub fn assert_queued_times<M>(&self, expected: usize) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that a mailable of this type was queued exactly this many times.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the count differs, listing what the fake recorded.

<a id="method.assert_not_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#177)

#### `pub fn assert_not_sent<M>(&self) -> &MailFake`

where M: [Mailable](trait.Mailable.md),

Assert that no mailable of this type was sent or queued.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when a mailable of this type was sent or queued, listing what the fake recorded.

<a id="method.assert_nothing_sent"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#187)

#### `pub fn assert_nothing_sent(&self) -> &MailFake`

Assert that no email was sent or queued.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when any email was sent or queued, listing what the fake recorded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-MailFake"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#241)

### `impl Debug for MailFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#242)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
