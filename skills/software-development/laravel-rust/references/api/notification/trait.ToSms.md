> Laravel Rust 0.1.4 · `laravel::notification::ToSms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ToSms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#153)

[laravel](../index.md)::[notification](index.md)

# Trait ToSms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#153)

``` rust
pub trait ToSms<N> {
    // Required method
    fn sms(&self, notifiable: &N) -> Result<impl Into<Message>, Error>;
}
```

A notification’s text message for one notifiable.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#163)

#### `fn sms(&self, notifiable: &N) -> Result<impl Into<Message>, Error>`

Build the text message this notifiable receives.

The message goes to the notifiable’s [number](trait.ReceivesSms.md#tymethod.sms_number "method laravel::notification::ReceivesSms::sms_number"). It may be an [`sms::Message`](../sms/struct.Message.md "struct laravel::sms::Message"), or the text as a `String` or `&str`.

<a id="errors"></a>

##### [§](#errors)Errors

Return any error that keeps the message from being built. The send fails with it, before any message is sent.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
