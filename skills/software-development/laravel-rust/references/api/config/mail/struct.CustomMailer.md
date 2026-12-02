> Laravel Rust 0.1.4 · `laravel::config::mail::CustomMailer` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/struct.CustomMailer.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#365)

[laravel](../../index.md)::[config](../index.md)::[mail](index.md)

# Struct CustomMailer 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#365)

``` rust
pub struct CustomMailer {
    pub driver: String,
    pub settings: Option<DriverSettings>,
}
```

A mailer that uses a transport the application or a package registers by name.

[`MailerConfig::custom`](enum.MailerConfig.md#method.custom "associated function laravel::config::mail::MailerConfig::custom") returns one.

<a id="fields"></a>

## Fields

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The driver’s name, matched case-insensitively.

<a id="structfield.settings"></a>

[§](#structfield.settings)`settings: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>DriverSettings</code>](../struct.DriverSettings.md)`>`

The mailer’s own settings, which the driver’s factory reads with [`MailerDefinition::settings`](../../mail/struct.MailerDefinition.md#method.settings).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CustomMailer"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#373)

### `impl CustomMailer`

<a id="method.settings"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#394)

#### `pub fn settings<T>(self, settings: T) -> CustomMailer`

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Gives the mailer settings of a type that the driver defines, for a driver that several mailers use with different options.

``` rust
use laravel::config::mail::{Mail, MailerConfig};

#[derive(Debug)]
struct PostmarkSettings {
    stream: String,
}

let mut mail = Mail::default();
mail.add_mailer(
    "broadcasts",
    MailerConfig::custom("postmark").settings(PostmarkSettings {
        stream: "broadcast".into(),
    }),
);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CustomMailer"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#364)

### `impl Clone for CustomMailer`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#364)

#### `fn clone(&self) -> CustomMailer`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CustomMailer"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#364)

### `impl Debug for CustomMailer`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#364)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CCustomMailer%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#400)

### `impl From<CustomMailer> for MailerConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#401)

#### `fn from(mailer: CustomMailer) -> MailerConfig`

Converts to this type from the input type.
