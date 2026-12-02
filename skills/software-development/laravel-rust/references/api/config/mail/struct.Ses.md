> Laravel Rust 0.1.4 · `laravel::config::mail::Ses` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/struct.Ses.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#266)

[laravel](../../index.md)::[config](../index.md)::[mail](index.md)

# Struct Ses 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#266)

``` rust
pub struct Ses {
    pub region: Option<String>,
    pub endpoint: Option<String>,
    pub credentials: Option<AwsCredentials>,
    pub configuration_set: Option<String>,
}
```

A mailer that sends email through Amazon SES, with the `ses` transport. Needs the `ses` feature.

The mailer passes attachments, inline images, and custom headers to SES, and turns tags into SES message tags. SES needs an `html` or `text` body, and sends only the bodies that the email has. SES has no idempotency key, so if a request times out after SES accepts the email, a retry can send the email twice.

``` rust
use laravel::config::mail::Ses;

let ses = Ses::new().region("eu-west-1").configuration_set("transactional");
```

<a id="fields"></a>

## Fields

<a id="structfield.region"></a>

[§](#structfield.region)`region: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The AWS region, or `None` for the region that the AWS SDK finds, such as from `AWS_REGION`.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Another SES endpoint, such as a local emulator’s endpoint.

<a id="structfield.credentials"></a>

[§](#structfield.credentials)`credentials: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>AwsCredentials</code>](../queue/struct.AwsCredentials.md)`>`

An access key, or `None` for the credentials that the AWS SDK finds, such as an instance’s role.

<a id="structfield.configuration_set"></a>

[§](#structfield.configuration_set)`configuration_set: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The configuration set that every email uses, for event publishing and dedicated IP pools.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Ses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#279)

### `impl Ses`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#282)

#### `pub fn new() -> Ses`

Returns a mailer that uses the region and credentials that the AWS SDK finds.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#294)

#### `pub fn from_env(env: &Env) -> Ses`

Returns a mailer that reads these variables when they’re set:

| Variable                                                          | Setting                                                 |
|-------------------------------------------------------------------|---------------------------------------------------------|
| `AWS_DEFAULT_REGION`                                              | `region`                                                |
| `AWS_ENDPOINT_URL_SESV2`                                          | `endpoint`                                              |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | `credentials`, when both the key and the secret are set |
| `SES_CONFIGURATION_SET`                                           | `configuration_set`                                     |

<a id="method.region"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#314)

#### `pub fn region(self, region: impl Into<String>) -> Ses`

Sets the AWS region.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#321)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> Ses`

Sends requests to another endpoint, such as a local emulator.

<a id="method.credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#329)

#### `pub fn credentials( self, key: impl Into<String>, secret: impl Into<String>, ) -> Ses`

Signs requests with the given access key, instead of the credentials that the AWS SDK finds.

<a id="method.configuration_set"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#340)

#### `pub fn configuration_set(self, name: impl Into<String>) -> Ses`

Sends every email with the given configuration set.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Ses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

### `impl Clone for Ses`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

#### `fn clone(&self) -> Ses`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Ses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

### `impl Debug for Ses`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Ses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

### `impl Default for Ses`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#265)

#### `fn default() -> Ses`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3CSes%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#346)

### `impl From<Ses> for MailerConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#347)

#### `fn from(mailer: Ses) -> MailerConfig`

Converts to this type from the input type.
