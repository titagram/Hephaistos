> Laravel Rust 0.1.4 · `laravel::mail::mailer` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.mailer.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#123)

[laravel](../index.md)::[mail](index.md)

# Function mailer 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#123)

``` rust
pub fn mailer(name: impl Into<String>) -> PendingMail
```

Start an email that the named mailer sends instead of the default mailer.

If no mailer has this name, the send fails.

``` rust
use laravel::mail::{self, Message};

mail::mailer("ses").to("taylor@laravel.com").send(Message::new().text("Hi")).await?;
```
