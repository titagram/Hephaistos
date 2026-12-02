> Laravel Rust 0.1.4 · `laravel::mail::TransportOption` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/trait.TransportOption.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#321)

[laravel](../index.md)::[mail](index.md)

# Trait TransportOption 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#321)

``` rust
pub trait TransportOption: Serialize + DeserializeOwned {
    const NAME: &'static str;
}
```

A transport’s own option, which [`Message::with`](struct.Message.md#method.with "method laravel::mail::Message::with") attaches and [`Email::option`](struct.Email.md#method.option "method laravel::mail::Email::option") reads back.

The email stores options as JSON under each type’s name, so they survive the queue. Transports ignore options of types they don’t read.

``` rust
use laravel::mail::TransportOption;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
pub struct MessageStream(pub String);

impl TransportOption for MessageStream {
    const NAME: &'static str = "postmark.message_stream";
}
```

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#323)

#### `const NAME: &'static str`

The name the email stores the option under. Prefix it with the transport’s name.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-TransportOption-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#60)

### `impl TransportOption for Template`

<a id="associatedconstant.NAME-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#61)

#### `const NAME: &'static str = "resend.template"`

<a id="impl-TransportOption-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#79)

### `impl TransportOption for Topic`

<a id="associatedconstant.NAME-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#80)

#### `const NAME: &'static str = "resend.topic"`
