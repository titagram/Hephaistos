> Laravel Rust 0.1.4 · `laravel::sms::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#36)

[laravel](../index.md)::[sms](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/fake.rs#36)

``` rust
pub fn fake() -> SmsFake
```

Record text messages instead of sending them, for tests.

``` rust
use laravel::sms;

let sms = sms::fake();

sms::to("+15555550123").send("Your sign-in code is 913642").await?;

sms.assert_sent_where(|sms| sms.to() == "+15555550123" && sms.text().contains("913642"));
```

The fake records each checked [`Sms`](struct.Sms.md "struct laravel::sms::Sms"), so an invalid number or an empty text fails as it would for a real send. `send` counts as sent, and `queue` counts as queued. The fake records a queued message when the current database transaction commits.

Every request and scope in the application shares the fake, but other applications don’t. Dropping the returned [`SmsFake`](struct.SmsFake.md "struct laravel::sms::SmsFake") restores the fake that was active before it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
