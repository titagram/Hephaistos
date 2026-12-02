> Laravel Rust 0.1.4 · `laravel::mail::to` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.to.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#108)

[laravel](../index.md)::[mail](index.md)

# Function to 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#108)

``` rust
pub fn to(recipients: impl Recipients) -> PendingMail
```

Start an email to these recipients.

You may add more recipients with [`cc`](struct.PendingMail.md#method.cc "method laravel::mail::PendingMail::cc") and [`bcc`](struct.PendingMail.md#method.bcc "method laravel::mail::PendingMail::bcc"). Then pass a [`Mailable`](trait.Mailable.md "trait laravel::mail::Mailable") to [`send`](struct.PendingMail.md#method.send "method laravel::mail::PendingMail::send"), [`queue`](struct.PendingMail.md#method.queue "method laravel::mail::PendingMail::queue"), or [`send_background`](struct.PendingMail.md#method.send_background "method laravel::mail::PendingMail::send_background").

``` rust
use laravel::mail::{self, Message};

mail::to(("taylor@laravel.com", "Taylor Otwell"))
    .bcc("audit@example.com")
    .send(Message::new().subject("Welcome").text("Thanks for signing up."))
    .await?;
```
