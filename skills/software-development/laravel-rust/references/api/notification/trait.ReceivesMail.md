> Laravel Rust 0.1.4 · `laravel::notification::ReceivesMail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.ReceivesMail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#185)

[laravel](../index.md)::[notification](index.md)

# Trait ReceivesMail 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#185)

``` rust
pub trait ReceivesMail {
    // Required method
    fn mail_address(&self) -> Option<Address>;
}
```

A notifiable that receives notification email, such as a user.

``` rust
use laravel::mail::Address;
use laravel::notification::ReceivesMail;

pub struct User {
    pub name: String,
    pub email: Option<String>,
}

impl ReceivesMail for User {
    fn mail_address(&self) -> Option<Address> {
        let email = self.email.as_ref()?;

        Some(Address::new(email).with_name(&self.name))
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.mail_address"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#189)

#### `fn mail_address(&self) -> Option<Address>`

The address that receives notification email.

Return `None` to skip email for this notifiable.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
