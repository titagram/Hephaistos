> Laravel Rust 0.1.4 · `laravel::broadcast::presence` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/fn.presence.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#47)

[laravel](../index.md)::[broadcast](index.md)

# Function presence 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#47)

``` rust
pub fn presence(name: impl Into<String>) -> PendingChannel
```

Choose a presence channel to send a message that isn’t an event.

Name the channel without the `presence-` prefix. An invalid channel name fails the send when the send is awaited.
