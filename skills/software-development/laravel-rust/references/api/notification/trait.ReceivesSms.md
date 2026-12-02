> Laravel Rust 0.1.4 · `laravel::notification::ReceivesSms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ReceivesSms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#208)

[laravel](../index.md)::[notification](index.md)

# Trait ReceivesSms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#208)

``` rust
pub trait ReceivesSms {
    // Required method
    fn sms_number(&self) -> Option<PhoneNumber>;
}
```

A notifiable that receives notification text messages, such as a user.

``` rust
use laravel::notification::ReceivesSms;
use laravel::sms::PhoneNumber;

pub struct User {
    pub phone: Option<String>,
}

impl ReceivesSms for User {
    fn sms_number(&self) -> Option<PhoneNumber> {
        self.phone.as_deref().map(PhoneNumber::new)
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.sms_number"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#212)

#### `fn sms_number(&self) -> Option<PhoneNumber>`

The number that receives notification text messages.

Return `None` to skip text messages for this notifiable.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
