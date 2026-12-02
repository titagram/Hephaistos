> Laravel Rust 0.1.4 · `laravel::config::mail::MailerConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/enum.MailerConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#125)

[laravel](../../index.md)::[config](../index.md)::[mail](index.md)

# Enum MailerConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#125)

``` rust
#[non_exhaustive]pub enum MailerConfig {
    Resend(Resend),
    Ses(Ses),
    Log,
    Failover(FailoverMailer),
    Custom(CustomMailer),
}
```

How a named mailer sends email.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Resend"></a>

### Resend([Resend](struct.Resend.md))

Sends email through Resend’s HTTP API.

<a id="variant.Ses"></a>

### Ses([Ses](struct.Ses.md))

Sends email through Amazon SES. Needs the `ses` feature.

<a id="variant.Log"></a>

### Log

Writes email to the application’s log, and sends nothing.

<a id="variant.Failover"></a>

### Failover([FailoverMailer](struct.FailoverMailer.md))

Sends email through the first of several other mailers that works. To learn more, read [`MailerConfig::failover`](#method.failover "associated function laravel::config::mail::MailerConfig::failover").

<a id="variant.Custom"></a>

### Custom([CustomMailer](struct.CustomMailer.md))

Sends email through a transport that the application or a package registers by name. To learn more, read [`MailerConfig::custom`](#method.custom "associated function laravel::config::mail::MailerConfig::custom").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#140)

### `impl MailerConfig`

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#150)

#### `pub fn custom(driver: impl Into<String>) -> CustomMailer`

Returns a mailer that uses a transport registered with [`Drivers::extend`](../../mail/struct.Drivers.md#method.extend).

``` rust
use laravel::config::mail::{Mail, MailerConfig};

let mut mail = Mail::default();
mail.add_mailer("postmark", MailerConfig::custom("postmark"));
```

<a id="method.failover"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#171)

#### `pub fn failover( mailers: impl IntoIterator<Item = impl Into<String>>, ) -> MailerConfig`

Returns a mailer that tries the named mailers in order, and stops at the first mailer that sends the email.

When a mailer returns an error, the failover mailer logs a warning with that mailer’s name and the error, and tries the next mailer. If every mailer fails, it returns the last error. If a provider accepts an email and then times out, the next mailer sends the same email again.

``` rust
use laravel::config::mail::{Mail, MailerConfig};

let mut mail = Mail::default();
mail.add_mailer("resilient", MailerConfig::failover(["resend", "ses"]));
```

<a id="method.driver"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#179)

#### `pub fn driver(&self) -> &str`

Returns the name of the transport that sends the mailer’s email.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#123)

### `impl Clone for MailerConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#123)

#### `fn clone(&self) -> MailerConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#123)

### `impl Debug for MailerConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#123)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CCustomMailer%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#400)

### `impl From<CustomMailer> for MailerConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#401)

#### `fn from(mailer: CustomMailer) -> MailerConfig`

Converts to this type from the input type.

<a id="impl-From%3CResend%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#246)

### `impl From<Resend> for MailerConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#247)

#### `fn from(mailer: Resend) -> MailerConfig`

Converts to this type from the input type.

<a id="impl-From%3CSes%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#346)

### `impl From<Ses> for MailerConfig`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#347)

#### `fn from(mailer: Ses) -> MailerConfig`

Converts to this type from the input type.
