> Laravel Rust 0.1.4 · `laravel::mail::render` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.render.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#187)

[laravel](../index.md)::[mail](index.md)

# Function render 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#187)

``` rust
pub fn render<M>(mailable: M) -> Result<Email, Error>where
    M: Mailable,
```

Render a mailable into the [`Email`](struct.Email.md "struct laravel::mail::Email") a transport would receive, without sending it. Use it to preview an email or test a mailable on its own.

``` rust
use laravel::mail::{self, Message};

let email = mail::render(Message::new().subject("Hi").html("<p>Hello</p>"))?;

assert_eq!(email.subject(), "Hi");
```

<a id="errors"></a>

## [§](#errors)Errors

Fails when the mailable can’t be built, a view can’t render, or a field is invalid. An email without recipients still renders.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
