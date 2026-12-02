> Laravel Rust 0.1.4 · `laravel::notification::to` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/fn.to.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#510)

[laravel](../index.md)::[notification](index.md)

# Function to 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#510)

``` rust
pub fn to<'a, N>(
    notifiables: impl Notifiables<'a, N>,
) -> PendingNotification<'a, N>where
    N: Sync,
```

Start a notification to these notifiables.

Pass the notification to [`send`](struct.PendingNotification.md#method.send "method laravel::notification::PendingNotification::send") or [`queue`](struct.PendingNotification.md#method.queue "method laravel::notification::PendingNotification::queue").

``` rust
use laravel::mail::{Address, Message};
use laravel::notification::{self, Mail, Notification, ReceivesMail, ToMail};

notification::to(&team).send(Deployed).await?;
```
