> Laravel Rust 0.1.4 · `laravel::config::mail::Mail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/struct.Mail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#44)

[laravel](../../index.md)::[config](../index.md)::[mail](index.md)

# Struct Mail 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#44)

``` rust
pub struct Mail {
    pub default: String,
    pub from: Address,
    pub queue_connection: Option<String>,
    pub queue: Option<String>,
    pub logo: Option<String>,
    pub mailers: BTreeMap<String, MailerConfig>,
}
```

The default sender and the named mailers, each using a transport.

| Field              | Variable                              | Default                                                                         |
|--------------------|---------------------------------------|---------------------------------------------------------------------------------|
| `default`          | `MAIL_MAILER`                         | `log`                                                                           |
| `from`             | `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | `hello@example.com`, with the application’s name                                |
| `queue_connection` | `MAIL_QUEUE_CONNECTION`               | The default queue connection                                                    |
| `queue`            | `MAIL_QUEUE`                          | The connection’s default queue                                                  |
| `logo`             | `MAIL_LOGO_URL`                       | None, so the header shows the application’s name                                |
| `mailers`          |                                       | `resend`, `ses`, `log`, and a `failover` mailer that tries `resend`, then `ses` |

The `resend` mailer reads `RESEND_API_KEY`. The `ses` mailer reads the AWS variables that [`Ses::from_env`](struct.Ses.md#method.from_env "associated function laravel::config::mail::Ses::from_env") lists. Reading the configuration doesn’t contact any provider. The default mailer, and every mailer that a failover mailer names, must exist when the application starts. A missing Resend key fails when you send an email, not at startup.

``` rust
use laravel::config::mail::{Mail, MailerConfig, Resend};
use laravel::config::{self, Env};

#[config::section]
fn mail(env: &Env) -> Mail {
    let mut mail = Mail::from_env(env);

    mail.add_mailer("marketing", Resend::new("re_marketing_key"));

    mail
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the mailer that `laravel::mail` uses when a send doesn’t name one.

<a id="structfield.from"></a>

[§](#structfield.from)`from: `[<code>Address</code>](../../mail/struct.Address.md)

The sender of every email that doesn’t set its own sender.

<a id="structfield.queue_connection"></a>

[§](#structfield.queue_connection)`queue_connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue connection for queued email, or `None` for the default queue connection.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue for queued email, or `None` for the queue connection’s default queue.

<a id="structfield.logo"></a>

[§](#structfield.logo)`logo: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The URL of the image that the `laravel::mail.message` view shows in its header, or `None` to show the application’s name. Mail clients load the image from the URL, so the URL must be public.

<a id="structfield.mailers"></a>

[§](#structfield.mailers)`mailers: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>MailerConfig</code>](enum.MailerConfig.md)`>`

The mailers, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Mail"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#80)

### `impl Mail`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#82)

#### `pub fn from_env(env: &Env) -> Mail`

Reads the section from the environment, starting from its defaults.

<a id="method.add_mailer"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#115)

#### `pub fn add_mailer( &mut self, name: impl Into<String>, mailer: impl Into<MailerConfig>, ) -> &mut Mail`

Adds a named mailer, replacing any mailer with the same name.

``` rust
use laravel::config::mail::{Mail, MailerConfig, Resend};

let mut mail = Mail::default();
mail.add_mailer("transactional", Resend::new("re_key"));
mail.add_mailer("postmark", MailerConfig::custom("postmark"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Mail"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#43)

### `impl Clone for Mail`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#43)

#### `fn clone(&self) -> Mail`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Mail"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#43)

### `impl Debug for Mail`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#43)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Mail"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#61)

### `impl Default for Mail`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#62)

#### `fn default() -> Mail`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
