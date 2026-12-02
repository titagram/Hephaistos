> Laravel Rust 0.1.4 · `laravel::mail::send_background` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.send_background.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#157)

[laravel](../index.md)::[mail](index.md)

# Function send_background 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#157)

``` rust
pub fn send_background<M>(mailable: M) -> Result<(), Error>where
    M: Mailable,
```

Send a mailable that sets its own recipients in the background, without waiting for the provider.

The send works as [`PendingMail::send_background`](struct.PendingMail.md#method.send_background "method laravel::mail::PendingMail::send_background") does.

<a id="errors"></a>

## [§](#errors)Errors

Fails for the same reasons as [`PendingMail::send_background`](struct.PendingMail.md#method.send_background "method laravel::mail::PendingMail::send_background"), such as a mailable that can’t render or an email with no recipients.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
