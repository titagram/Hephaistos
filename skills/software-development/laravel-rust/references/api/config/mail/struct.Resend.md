> Laravel Rust 0.1.4 · `laravel::config::mail::Resend` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/mail/struct.Resend.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#201)

[laravel](../../index.md)::[config](../index.md)::[mail](index.md)

# Struct Resend 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#201)

``` rust
pub struct Resend {
    pub key: String,
    pub endpoint: String,
    pub timeout: ExactDuration,
}
```

A mailer that sends email through Resend’s HTTP API, with the `resend` transport.

Each request sends the email’s ID as its `Idempotency-Key`, so a retry after a timeout doesn’t send the email twice. When an email has no `text` body, Resend generates one from the HTML.

``` rust
use laravel::config::mail::Resend;

let resend = Resend::new("re_123");
```

<a id="fields"></a>

## Fields

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The API key. The `Debug` output never includes it.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The API’s origin. The default is `https://api.resend.com`. Change it for a test server or a proxy.

<a id="structfield.timeout"></a>

[§](#structfield.timeout)`timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long one request may take. The default is ten seconds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Resend"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#211)

### `impl Resend`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#214)

#### `pub fn new(key: impl Into<String>) -> Resend`

Returns a mailer that uses the given API key, the endpoint `https://api.resend.com`, and a ten-second timeout.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#224)

#### `pub fn from_env(env: &Env) -> Resend`

Returns a mailer that uses the key in `RESEND_API_KEY`, or an empty key when the variable isn’t set. Sending with an empty key fails.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#230)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> Resend`

Sends requests to another origin, such as a proxy.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Resend"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#200)

### `impl Clone for Resend`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#200)

#### `fn clone(&self) -> Resend`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Resend"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#236)

### `impl Debug for Resend`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#237)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CResend%3E-for-MailerConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#246)

### `impl From<Resend> for MailerConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mail.rs#247)

#### `fn from(mailer: Resend) -> MailerConfig`

Converts to this type from the input type.
