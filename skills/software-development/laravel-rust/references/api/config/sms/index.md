> Laravel Rust 0.1.4 · `laravel::config::sms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/sms/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#35)

[laravel](../../index.md)::[config](../index.md)

# Module sms 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#35)

The `sms` configuration section, which holds the named SMS senders, the default `from` number, and the queue that delivers queued messages.

<a id="structs"></a>

## Structs

[Sms](struct.Sms.md)  
The default `from` number and the named SMS senders.

[Telnyx](struct.Telnyx.md)  
A sender that sends messages through Telnyx’s `POST /v2/messages` endpoint.

<a id="enums"></a>

## Enums

[SenderConfig](enum.SenderConfig.md)  
How a named sender sends messages.
