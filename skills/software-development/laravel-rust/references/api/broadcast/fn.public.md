> Laravel Rust 0.1.4 · `laravel::broadcast::public` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/fn.public.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#17)

[laravel](../index.md)::[broadcast](index.md)

# Function public 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/anonymous.rs#17)

``` rust
pub fn public(name: impl Into<String>) -> PendingChannel
```

Choose a public channel to send a message that isn’t an event, such as an export’s progress.

An invalid channel name fails the send when the send is awaited.
