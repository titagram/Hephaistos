> Laravel Rust 0.1.4 · `laravel::sms::PendingSms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.PendingSms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#21)

[laravel](../index.md)::[sms](index.md)

# Struct PendingSms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#21)

``` rust
pub struct PendingSms { /* private fields */ }
```

The recipient and sender of a text message that is waiting for its message.

Start one with [`sms::to`](fn.to.md "fn laravel::sms::to").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#26)

### `impl PendingSms`

<a id="method.sender"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#42)

#### `pub fn sender(self, name: impl Into<String>) -> PendingSms`

Send through the named sender instead of the default sender.

If no sender has this name, the send fails.

``` rust
use laravel::sms;

sms::to("+15555550123").sender("alerts").send("The deploy finished.").await?;
```

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#71)

#### `pub fn send(self, message: impl Into<Message>) -> PendingSend`

Send the message now and wait for the provider to accept it.

``` rust
use laravel::sms;

let sent = sms::to("+15555550123").send("Your sign-in code is 913642").await?;
let provider_id = sent.id();
```

Awaiting the returned [`PendingSend`](struct.PendingSend.md "struct laravel::sms::PendingSend") checks the message, calls the sender, and returns the provider’s [`SentSms`](struct.SentSms.md "struct laravel::sms::SentSms"). The send doesn’t wait for a database transaction to commit. If you drop the `PendingSend` without awaiting it, nothing is sent.

<a id="errors"></a>

##### [§](#errors)Errors

Awaiting fails when the number or the message is invalid, the sender isn’t defined, or the provider fails or refuses the message.

<a id="panics"></a>

##### [§](#panics)Panics

Awaiting panics outside an application context.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#114)

#### `pub fn queue(self, message: impl Into<Message>) -> PendingQueue`

Queue the message for a worker to send, with retries when the provider fails.

``` rust
use laravel::sms;
use laravel::time::ToSpan;

sms::to("+15555550123")
    .queue("Your order shipped.")
    .delay(5.minutes())
    .on_queue("sms")
    .await?;
```

Awaiting the returned [`PendingQueue`](struct.PendingQueue.md "struct laravel::sms::PendingQueue") checks the message and dispatches a delivery job that holds it, encrypted with the application key. A worker decrypts the message with the current key or a previous key. Like other jobs, the delivery job waits for the current database transaction to commit.

The job makes up to three attempts. The second attempt runs ten seconds after the first, and the third runs a minute after the second. Every attempt sends the same idempotency key. If Telnyx rejects the message with a `4xx` status, the job fails without another attempt. The exceptions are `408`, `429`, and a `409` that says a request with the same idempotency key is still running.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Awaiting fails when the number or the message is invalid, the sender or queue connection isn’t defined, the application has no key, or the job can’t be dispatched.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Awaiting panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#20)

### `impl Debug for PendingSms`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/pending.rs#20)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
