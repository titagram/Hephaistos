> Laravel Rust 0.1.4 · `laravel::mail::Transport` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/trait.Transport.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/transport.rs#39)

[laravel](../index.md)::[mail](index.md)

# Trait Transport 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/transport.rs#39)

``` rust
pub trait Transport:
    Send
    + Sync
    + 'static {
    // Required method
    fn send(
        &self,
        email: &Email,
    ) -> impl Future<Output = Result<SentMessage, Error>> + Send;
}
```

Sends rendered email through a provider.

Every mailer sends its email through a `Transport`.

Laravel has Resend, SES, log, and failover transports. A package adds another by implementing this trait and registering a named factory with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::mail::Drivers::extend"):

``` rust
use laravel::mail::{Email, SentMessage, Transport};

struct PostmarkTransport { token: String }

impl Transport for PostmarkTransport {
    async fn send(&self, email: &Email) -> laravel::Result<SentMessage> {
        // POST https://api.postmarkapp.com/email...
        Ok(SentMessage::new("b7bc2f4a-e38e-4336-af7d-e6c392c2f817"))
    }
}
```

The email arrives rendered and checked, and Laravel has already read its storage and local attachments. Laravel wraps each call in a `mail.send` span, so a transport needs no tracing of its own. If an error carries an HTTP client response with a 4xx status other than 408, 409, or 429, a queued email fails without another attempt.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.send"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/transport.rs#45)

#### `fn send( &self, email: &Email, ) -> impl Future<Output = Result<SentMessage, Error>> + Send`

Send the email and report the provider’s message ID, if the provider returns one.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the provider can’t be reached or doesn’t accept the email.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
