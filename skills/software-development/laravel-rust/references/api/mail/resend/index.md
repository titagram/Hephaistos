> Laravel Rust 0.1.4 · `laravel::mail::resend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/resend/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#13)

[laravel](../../index.md)::[mail](../index.md)

# Module resend 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail.rs#13)

Options that only the Resend transport reads: hosted templates and topics.

``` rust
use laravel::mail::{Message, resend};

let welcome = Message::new()
    .subject("Welcome to Acme")
    .with(resend::Template::new("welcome").variable("CTA_LINK", "https://acme.test/start"));

let changelog = Message::new()
    .subject("What's new")
    .html("<p>...</p>")
    .with(resend::Topic::new("product-updates"));
```

Other transports ignore these options.

<a id="structs"></a>

## Structs

[Template](struct.Template.md)  
A published Resend template that supplies the email’s body, with its variables.

[Topic](struct.Topic.md)  
The Resend topic the email belongs to.
