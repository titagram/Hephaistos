> Laravel Rust 0.1.4 · `laravel::sms::to` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/fn.to.html)

[laravel](../index.md)::[sms](index.md)

# Function to 



``` rust
pub fn to(number: impl Into<PhoneNumber>) -> PendingSms
```

Start a text message to this number.

Pass the message to [`send`](struct.PendingSms.md#method.send "method laravel::sms::PendingSms::send") or [`queue`](struct.PendingSms.md#method.queue "method laravel::sms::PendingSms::queue").

``` rust
use laravel::sms;

sms::to("+15555550123").send("Your table is ready.").await?;
```
