> Laravel Rust 0.1.4 · `laravel::broadcast::private` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/fn.private.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#38)

[laravel](../index.md)::[broadcast](index.md)

# Function private 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#38)

``` rust
pub fn private(name: impl Into<String>) -> PendingChannel
```

Choose a private channel to send a message that isn’t an event.

Name the channel without the `private-` prefix. An invalid channel name fails the send when the send is awaited.

``` rust
use laravel::broadcast;
use serde_json::json;

broadcast::private("exports.42")
    .send("export.progress", json!({"percent": 75}))
    .to_others()
    .await?;
```
