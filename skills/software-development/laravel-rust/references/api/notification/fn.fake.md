> Laravel Rust 0.1.4 · `laravel::notification::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#53)

[laravel](../index.md)::[notification](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification/fake.rs#53)

``` rust
pub fn fake() -> NotificationFake
```

Record notifications instead of sending them, for tests.

``` rust
use laravel::notification;

let notifications = notification::fake();

notification::to(&user).send(Deployed).await?;

notifications.assert_sent_where::<Deployed>(|sent| {
    sent.mail().is_some_and(|email| email.subject() == "Deployed") && sent.sms().is_none()
});
```

The fake records one [`SentNotification`](struct.SentNotification.md "struct laravel::notification::SentNotification") for each notifiable that receives at least one channel. Each record holds the notification and the message each channel built. Laravel renders and checks the messages as it does for real sends, so a template error or an invalid number fails the test.

While the fake is active, notifications don’t reach the mail or SMS fakes. The fake records a queued notification when the current database transaction commits. Every request and scope in the application shares the fake, but other applications don’t. Dropping the returned [`NotificationFake`](struct.NotificationFake.md "struct laravel::notification::NotificationFake") restores the fake that was active before it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
