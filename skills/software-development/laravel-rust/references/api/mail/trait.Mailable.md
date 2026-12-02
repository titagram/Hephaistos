> Laravel Rust 0.1.4 · `laravel::mail::Mailable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/trait.Mailable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#41)

[laravel](../index.md)::[mail](index.md)

# Trait Mailable 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#41)

``` rust
pub trait Mailable:
    Send
    + Sync
    + 'static {
    // Required method
    fn build(&self) -> Result<Message, Error>;
}
```

An email the application sends, defined as a type that builds a [`Message`](struct.Message.md "struct laravel::mail::Message").

``` rust
use laravel::mail::{Mailable, Message};
use laravel::view::{data, view};

pub struct OrderShipped {
    pub order_id: u64,
    pub tracking_url: String,
}

impl Mailable for OrderShipped {
    fn build(&self) -> laravel::Result<Message> {
        Ok(Message::new()
            .subject(format!("Order #{} has shipped", self.order_id))
            .view(view("mail.order-shipped", data! {
                order_id => self.order_id,
                tracking_url => self.tracking_url,
            })))
    }
}
```

`build` runs once, when the email is sent or queued, in the context of the code that sends it. It borrows the mailable, so a [mail fake](fn.fake.md "fn laravel::mail::fake") can keep the mailable and a test can assert on its fields.

[`Message`](struct.Message.md "struct laravel::mail::Message") implements `Mailable` too, for an email that needs no struct of its own. To pass a struct’s fields to a view without writing `build`, derive [`Mailable`](derive.Mailable.md "derive laravel::mail::Mailable").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.build"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#48)

#### `fn build(&self) -> Result<Message, Error>`

Build the message to send.

<a id="errors"></a>

##### [§](#errors)Errors

Return any error that keeps the message from being built, such as a route that can’t be found. The send fails with it.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Mailable-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#51)

### `impl Mailable for Message`

<a id="impl-Mailable-for-ResetPasswordEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#310)

### `impl Mailable for ResetPasswordEmail`

<a id="impl-Mailable-for-VerificationEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#218)

### `impl Mailable for VerificationEmail`
