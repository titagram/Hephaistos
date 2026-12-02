> Laravel Rust 0.1.4 · `laravel::sms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/sms.rs#1)

[laravel](../index.md)

# Module sms 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/sms.rs#1)

Send text messages through Telnyx, or into the log.

A text message reaches a user who isn’t reading their email, as a sign-in code or an urgent alert does. `sms::to` names the recipient, and `send` or `queue` sends a message:

``` rust
use laravel::sms;
use laravel::time::ToSpan;

sms::to("+15555550123").send("Your sign-in code is 913642").await?;
sms::to("+15555550123").queue("Your order shipped.").delay(5.minutes()).await?;
sms::to("+15555550123").sender("alerts").send("The deploy finished.").await?;
```

Each send checks the message before it returns, so an invalid number, an empty text, or a `from` value with control characters fails the send. Laravel doesn’t count or split the text. Named senders choose the provider. The `SMS_SENDER` variable selects the default, which must exist when the application boots. A missing Telnyx key fails when you send, not at startup.

Each send runs in an `sms.send` span with the sender’s name, its driver, the message’s ID, and the provider’s message ID. A successful send logs `SMS sent` at `debug`. Both use the `laravel::sms` target. The [SMS guide](../../manual/sms.md) covers configuration, phone numbers, and testing with [`fake`](fn.fake.md "fn laravel::sms::fake").

<a id="structs"></a>

## Structs

[Message](struct.Message.md)  
The text and sender of a text message before Laravel checks it.

[PendingQueue](struct.PendingQueue.md)  
A text message that is queued when you await it.

[PendingSend](struct.PendingSend.md)  
A text message that is sent when you await it.

[PendingSms](struct.PendingSms.md)  
The recipient and sender of a text message that is waiting for its message.

[PhoneNumber](struct.PhoneNumber.md)  
A phone number in E.164 form, such as `+15555550123`.

[QueuedSms](struct.QueuedSms.md)  
A queued message that [`SmsFake`](struct.SmsFake.md "struct laravel::sms::SmsFake") recorded.

[SentSms](struct.SentSms.md)  
What a sender reports about a message it sent.

[Sms](struct.Sms.md)  
A checked text message, as a sender receives it, with its recipient in E.164 form.

[SmsFake](struct.SmsFake.md)  
The text messages that [`fake()`](fn.fake.md "fn laravel::sms::fake") recorded, with assertions.

<a id="functions"></a>

## Functions

[fake](fn.fake.md)  
Record text messages instead of sending them, for tests.

[to](fn.to.md)  
Start a text message to this number.
