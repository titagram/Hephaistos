> Laravel Rust 0.1.4 · `laravel::config::reverb` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#30)

[laravel](../../index.md)::[config](../index.md)

# Module reverb 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#30)

The `reverb` configuration section, which holds the address the `reverb:start` server listens on and the applications it accepts connections for.

<a id="structs"></a>

## Structs

[App](struct.App.md)  
An application that connects to the Reverb server: its credentials and the limits on its connections.

[RateLimit](struct.RateLimit.md)  
How many messages a connection may send in each window.

[Reverb](struct.Reverb.md)  
The Reverb server that `reverb:start` runs: the address it listens on and the applications it serves.

[Tls](struct.Tls.md)  
The certificate the Reverb server proves its identity with. A relative path resolves against the application’s [base path](../app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path").

<a id="enums"></a>

## Enums

[ClientEvents](enum.ClientEvents.md)  
Which browsers may send client events, the `client-` events that Echo’s `whisper` sends to the other subscribers of a channel.
