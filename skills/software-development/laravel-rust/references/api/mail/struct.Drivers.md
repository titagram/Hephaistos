> Laravel Rust 0.1.4 · `laravel::mail::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#61)

[laravel](../index.md)::[mail](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#61)

``` rust
pub struct Drivers { /* private fields */ }
```

Mail transport factories, registered before the application boots.

A mailer configured with [`MailerConfig::custom`](../config/mail/enum.MailerConfig.md#method.custom "associated function laravel::config::mail::MailerConfig::custom") names its driver. On the mailer’s first send, the driver’s factory creates the mailer’s transport. A later registration under the same name replaces an earlier one, including the built-in `resend`, `ses`, `log`, and `failover` drivers.

``` rust
use laravel::Application;
use laravel::config::mail::MailerConfig;
use laravel::mail::{Email, SentMessage, Transport};

struct Postmark { token: String }

impl Transport for Postmark {
    async fn send(&self, email: &Email) -> laravel::Result<SentMessage> {
        // POST https://api.postmarkapp.com/email...
        Ok(SentMessage::default())
    }
}

Application::configure()
    .with_config(|config, _| {
        config.mail.add_mailer("postmark", MailerConfig::custom("postmark"));
    })
    .with_services(|app| {
        app.mail().extend("postmark", async |_app, _definition| Ok(Postmark { token: "secret".into() }));
    });
```

The factory runs once for each mailer that uses the driver and receives that mailer’s [`MailerDefinition`](struct.MailerDefinition.md "struct laravel::mail::MailerDefinition"). To configure one driver differently for several mailers, give each mailer its own [settings](../config/mail/struct.CustomMailer.md#method.settings "method laravel::config::mail::CustomMailer::settings") and read them with [`MailerDefinition::settings`](struct.MailerDefinition.md#method.settings "method laravel::mail::MailerDefinition::settings").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#73)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#81)

#### `pub fn extend<T, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where T: [Transport](trait.Transport.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md), [MailerDefinition](struct.MailerDefinition.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a transport factory under a case-insensitive driver name.

The factory receives the container and the definition of the mailer that needs a transport. The container has the final configuration and resolves services asynchronously. The factory runs on the mailer’s first send, in its own context, as a service’s factory does. If the factory fails or panics, that send fails, and the next send calls the factory again.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#65)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#66)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#60)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#60)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
