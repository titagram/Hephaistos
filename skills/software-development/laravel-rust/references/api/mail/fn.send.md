> Laravel Rust 0.1.4 · `laravel::mail::send` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.send.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#131)

[laravel](../index.md)::[mail](index.md)

# Function send 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#131)

``` rust
pub fn send<M>(mailable: M) -> PendingSend<M>where
    M: Mailable,
```

Send a mailable that sets its own recipients now, and wait for the provider.

Awaiting it works as [`PendingMail::send`](struct.PendingMail.md#method.send "method laravel::mail::PendingMail::send") does.
