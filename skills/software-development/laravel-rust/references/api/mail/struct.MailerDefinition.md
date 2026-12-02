> Laravel Rust 0.1.4 · `laravel::mail::MailerDefinition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.MailerDefinition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#160)

[laravel](../index.md)::[mail](index.md)

# Struct MailerDefinition 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#160)

``` rust
pub struct MailerDefinition { /* private fields */ }
```

The name and configuration of the mailer that a driver’s factory creates a transport for.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MailerDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#165)

### `impl MailerDefinition`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#175)

#### `pub fn name(&self) -> &str`

The mailer’s name, as configured.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#184)

#### `pub const fn config(&self) -> &MailerConfig`

The mailer’s configuration.

When an application replaces a built-in driver’s factory, this holds the built-in transport’s settings.

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#196)

#### `pub fn settings<T>(&self) -> Result<&T, Error>`

where T: 'static,

The mailer’s own settings, deserialized as the driver’s settings type.

An application gives these settings with [`CustomMailer::settings`](../config/mail/struct.CustomMailer.md#method.settings "method laravel::config::mail::CustomMailer::settings").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the mailer has no settings or its settings are of another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MailerDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#159)

### `impl Clone for MailerDefinition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#159)

#### `fn clone(&self) -> MailerDefinition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MailerDefinition"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#159)

### `impl Debug for MailerDefinition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/drivers.rs#159)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
