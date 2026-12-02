> Laravel Rust 0.1.4 · `laravel::notification::ToChannel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ToChannel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#326)

[laravel](../index.md)::[notification](index.md)

# Trait ToChannel 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#326)

``` rust
pub trait ToChannel<C, N>where
    C: Channel,{
    // Required method
    fn message(
        &self,
        notifiable: &N,
    ) -> Result<impl Into<<C as Channel>::Message>, Error>;
}
```

A notification’s message on a package [`Channel`](trait.Channel.md "trait laravel::notification::Channel") for one notifiable.

In a [`#[notification]`](https://docs.rs/laravel-rust/0.1.4/laravel/notification/macro@crate::notification) impl, write it as a method marked `#[via(Channel)]`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#336)

#### `fn message( &self, notifiable: &N, ) -> Result<impl Into<<C as Channel>::Message>, Error>`

Build the message this notifiable receives.

The message goes to the notifiable’s [route](trait.Receives.md#tymethod.route "method laravel::notification::Receives::route"). It may be any value that converts into the channel’s [`Message`](trait.Channel.md#associatedtype.Message "associated type laravel::notification::Channel::Message").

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
