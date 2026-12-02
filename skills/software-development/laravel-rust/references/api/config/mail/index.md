> Laravel Rust 0.1.4 · `laravel::config::mail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#25)

[laravel](../../index.md)::[config](../index.md)

# Module mail 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#25)

The `mail` configuration section, which holds the named mailers, the default sender, and the queue that delivers queued email.

<a id="structs"></a>

## Structs

[CustomMailer](struct.CustomMailer.md)  
A mailer that uses a transport the application or a package registers by name.

[FailoverMailer](struct.FailoverMailer.md)  
A mailer that uses other mailers in order, with the `failover` transport.

[Mail](struct.Mail.md)  
The default sender and the named mailers, each using a transport.

[Resend](struct.Resend.md)  
A mailer that sends email through Resend’s HTTP API, with the `resend` transport.

[Ses](struct.Ses.md)  
A mailer that sends email through Amazon SES, with the `ses` transport. Needs the `ses` feature.

<a id="enums"></a>

## Enums

[MailerConfig](enum.MailerConfig.md)  
How a named mailer sends email.
