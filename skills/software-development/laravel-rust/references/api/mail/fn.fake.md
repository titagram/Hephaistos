> Laravel Rust 0.1.4 · `laravel::mail::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#43)

[laravel](../index.md)::[mail](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/fake.rs#43)

``` rust
pub fn fake() -> MailFake
```

Record email instead of sending it, for tests.

``` rust
use laravel::mail::{self, Message};

let mail = mail::fake();

mail::to("taylor@laravel.com").send(Message::new().subject("Welcome")).await?;

mail.assert_sent_where::<Message>(|sent| sent.has_to("taylor@laravel.com") && sent.subject() == "Welcome");
```

The fake records the rendered [`Email`](struct.Email.md "struct laravel::mail::Email") with the mailable that built it. Views render and fields are checked as they are for real email, and a test can read the mailable’s own fields. A faked `send` or `queue` reads each storage and local attachment as a real send would, and fails when a file is missing or the attachments total more than 25 MiB.

`send` and `send_background` count as sent, and `queue` counts as queued. The fake records a queued email when the current database transaction commits, and a background email when it would start sending. A faked `send` returns a [`SentMessage`](struct.SentMessage.md "struct laravel::mail::SentMessage") without a provider ID.

Every request and scope in the application shares the fake, but other applications don’t. Dropping the returned [`MailFake`](struct.MailFake.md "struct laravel::mail::MailFake") restores the fake that was active before it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
