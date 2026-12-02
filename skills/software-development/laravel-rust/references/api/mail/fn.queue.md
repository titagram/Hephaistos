> Laravel Rust 0.1.4 · `laravel::mail::queue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/fn.queue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#139)

[laravel](../index.md)::[mail](index.md)

# Function queue 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#139)

``` rust
pub fn queue<M>(mailable: M) -> PendingQueue<M>where
    M: Mailable,
```

Queue a mailable that sets its own recipients for a worker to send.

Awaiting it works as [`PendingMail::queue`](struct.PendingMail.md#method.queue "method laravel::mail::PendingMail::queue") does.
