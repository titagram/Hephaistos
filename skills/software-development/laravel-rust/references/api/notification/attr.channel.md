> Laravel Rust 0.1.4 · `laravel::notification::channel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/attr.channel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#64)

[laravel](../index.md)::[notification](index.md)

# Attribute Macro channel 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#64)

``` rust
#[channel]
```

Implement a package notification [`Channel`](trait.Channel.md "trait laravel::notification::Channel") from the impl that holds its async `send` function.

Write the attribute as `#[notification::channel]` or `#[notification::channel(name = "slack")]`. `send` takes the route and the message, and its argument types become the channel’s [`Route`](trait.Channel.md#associatedtype.Route "associated type laravel::notification::Channel::Route") and [`Message`](trait.Channel.md#associatedtype.Message "associated type laravel::notification::Channel::Message").

The attribute registers the channel’s delivery job, which makes up to three attempts. The second attempt runs ten seconds after the first, and the third runs a minute after the second. The job stores the route and the message encrypted with the application key, so both types must implement `Serialize` and `Deserialize`. `send` runs in the application’s context, both in the code that sends the notification and on the queue worker. If two channels or jobs share a name, the application fails to boot.

``` rust
use laravel::http::client;
use laravel::notification;
use serde::{Deserialize, Serialize};

#[derive(Clone, Copy)]
pub struct Slack;

#[derive(Serialize, Deserialize)]
pub struct SlackMessage {
    pub text: String,
}

impl From<String> for SlackMessage {
    fn from(text: String) -> Self {
        Self { text }
    }
}

#[notification::channel(name = "slack")]
impl Slack {
    async fn send(webhook: String, message: SlackMessage) -> laravel::Result<()> {
        client::post(webhook).json(&message).ensure_successful().await?;

        Ok(())
    }
}
```
