> Laravel Rust 0.1.4 · `laravel::notification::ToMail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ToMail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#139)

[laravel](../index.md)::[notification](index.md)

# Trait ToMail 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#139)

``` rust
pub trait ToMail<N> {
    // Required method
    fn mail(&self, notifiable: &N) -> Result<impl Mailable, Error>;
}
```

A notification’s email for one notifiable.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.mail"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#149)

#### `fn mail(&self, notifiable: &N) -> Result<impl Mailable, Error>`

Build the email this notifiable receives.

The email may be any [`Mailable`](../mail/trait.Mailable.md "trait laravel::mail::Mailable"), including a derived one. The send adds the notifiable’s [mail address](trait.ReceivesMail.md#tymethod.mail_address "method laravel::notification::ReceivesMail::mail_address") to the email’s recipients.

<a id="errors"></a>

##### [§](#errors)Errors

Return any error that keeps the email from being built, such as a route that can’t be found. The send fails with it, before any message is sent.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
