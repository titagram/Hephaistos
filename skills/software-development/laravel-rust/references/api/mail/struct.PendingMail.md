> Laravel Rust 0.1.4 · `laravel::mail::PendingMail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.PendingMail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#28)

[laravel](../index.md)::[mail](index.md)

# Struct PendingMail 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#28)

``` rust
pub struct PendingMail { /* private fields */ }
```

The recipients and mailer of an email that is waiting for its mailable.

Start one with [`mail::to`](fn.to.md "fn laravel::mail::to") or [`mail::mailer`](fn.mailer.md "fn laravel::mail::mailer"), then pass a [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") to [`send`](#method.send "method laravel::mail::PendingMail::send"), [`queue`](#method.queue "method laravel::mail::PendingMail::queue"), or [`send_background`](#method.send_background "method laravel::mail::PendingMail::send_background").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingMail"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#33)

### `impl PendingMail`

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#42)

#### `pub fn to(self, recipients: impl Recipients) -> PendingMail`

Add recipients to the email’s `To` header.

<a id="method.cc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#48)

#### `pub fn cc(self, recipients: impl Recipients) -> PendingMail`

Add recipients to the email’s `Cc` header.

<a id="method.bcc"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#54)

#### `pub fn bcc(self, recipients: impl Recipients) -> PendingMail`

Add blind carbon copy recipients, which other recipients don’t see.

<a id="method.mailer"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#62)

#### `pub fn mailer(self, name: impl Into<String>) -> PendingMail`

Send through the named mailer instead of the default mailer.

If no mailer has this name, the send fails.

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#92)

#### `pub fn send<M>(self, mailable: M) -> PendingSend<M>`

where M: [Mailable](trait.Mailable.md),

Send the mailable now and wait for the provider to accept it.

``` rust
use laravel::mail::{self, Message};

let sent = mail::to("taylor@laravel.com").send(Message::new().text("Hi")).await?;
let provider_id = sent.id();
```

Awaiting the returned [`PendingSend`](struct.PendingSend.md "struct laravel::mail::PendingSend") builds and renders the mailable, calls the transport, and returns the provider’s [`SentMessage`](struct.SentMessage.md "struct laravel::mail::SentMessage"). The send doesn’t wait for a database transaction to commit. If you drop the `PendingSend` without awaiting it, nothing is sent.

<a id="errors"></a>

##### [§](#errors)Errors

Awaiting fails when the mailable can’t be built or rendered, the email has no recipients, the mailer isn’t defined, or the transport fails.

<a id="panics"></a>

##### [§](#panics)Panics

Awaiting panics outside an application context.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#134)

#### `pub fn queue<M>(self, mailable: M) -> PendingQueue<M>`

where M: [Mailable](trait.Mailable.md),

Queue the mailable for a worker to send, with retries when the provider fails.

``` rust
use laravel::mail::{self, Message};
use laravel::time::ToSpan;

mail::to("taylor@laravel.com")
    .queue(Message::new().text("Hi"))
    .delay(10.minutes())
    .on_queue("mail")
    .await?;
```

Awaiting the returned [`PendingQueue`](struct.PendingQueue.md "struct laravel::mail::PendingQueue") renders the email and dispatches a delivery job that holds it, encrypted with the application key. A worker decrypts the email with the current key or a previous key. Like other jobs, the delivery job waits for the current database transaction to commit.

The job makes up to three attempts. The second attempt runs ten seconds after the first, and the third runs a minute after the second. When the provider rejects the email permanently, such as with a `422` response, the job fails without another attempt.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Awaiting fails when the mailable can’t be built or rendered, the email has no recipients, the mailer or queue connection isn’t defined, the application has no key, or the job can’t be dispatched.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Awaiting panics outside an application context.

<a id="method.send_background"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#171)

#### `pub fn send_background<M>(self, mailable: M) -> Result<(), Error>`

where M: [Mailable](trait.Mailable.md),

Send the mailable in the background, without waiting for the provider.

``` rust
use laravel::mail::{self, Message};

mail::to("taylor@laravel.com").send_background(Message::new().text("Hi"))?;
```

`send_background` builds and renders the mailable before it returns. The transport then runs in a background task that keeps the caller’s context and tracing span, and the application’s error handler reports any error from the transport.

Inside a database transaction, the send waits for the commit, and a rollback discards it. Shutdown waits for background sends until its deadline. A background send isn’t retried, so use [`queue`](#method.queue "method laravel::mail::PendingMail::queue") for email that must arrive.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the mailable can’t be built or rendered, the email has no recipients, the mailer isn’t defined, there’s no Tokio runtime, or the application is shutting down. Errors from the transport go to the error handler instead.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingMail"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#223)

### `impl Debug for PendingMail`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/pending.rs#224)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
