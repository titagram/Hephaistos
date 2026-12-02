> Laravel Rust 0.1.4 · `laravel::config::sms::Telnyx` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/sms/struct.Telnyx.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#141)

[laravel](../../index.md)::[config](../index.md)::[sms](index.md)

# Struct Telnyx 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#141)

``` rust
pub struct Telnyx {
    pub key: String,
    pub messaging_profile_id: Option<String>,
    pub from: Option<String>,
    pub endpoint: String,
    pub timeout: ExactDuration,
}
```

A sender that sends messages through Telnyx’s `POST /v2/messages` endpoint.

Telnyx needs a `from` number, a messaging profile, or both. With only a messaging profile, Telnyx sends from the profile’s number pool. When both are set, each request sends both. The `from` number is the message’s own `from` value. If the message has none, the sender uses its [`from`](#method.from "method laravel::config::sms::Telnyx::from") field, and then `SMS_FROM`.

Each request sends the API key as a bearer token, and the message’s ID as its `Idempotency-Key`. For up to 24 hours, when a retry repeats a request that Telnyx already accepted, Telnyx returns its first response instead of sending the message again.

``` rust
use laravel::config::sms::Telnyx;

let telnyx = Telnyx::new("KEY0123")
    .messaging_profile_id("40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61")
    .from("+15555550150");
```

<a id="fields"></a>

## Fields

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The API key. The `Debug` output never includes it.

<a id="structfield.messaging_profile_id"></a>

[§](#structfield.messaging_profile_id)`messaging_profile_id: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The messaging profile that sends each message, or `None` to send with only a `from` number.

<a id="structfield.from"></a>

[§](#structfield.from)`from: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The number or sender ID that this sender’s messages come from, in place of `SMS_FROM`.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The API’s origin. The default is `https://api.telnyx.com`. Change it for a test server or a proxy.

<a id="structfield.timeout"></a>

[§](#structfield.timeout)`timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long one request may take. The default is ten seconds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Telnyx"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#156)

### `impl Telnyx`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#159)

#### `pub fn new(key: impl Into<String>) -> Telnyx`

Returns a sender that uses the given API key, no messaging profile, the endpoint `https://api.telnyx.com`, and a ten-second timeout.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#172)

#### `pub fn from_env(env: &Env) -> Telnyx`

Returns a sender that reads its key from `TELNYX_KEY`, or from `TELNYX_API_KEY` when `TELNYX_KEY` isn’t set. It also reads `TELNYX_MESSAGING_PROFILE_ID` when that variable is set.

<a id="method.messaging_profile_id"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#185)

#### `pub fn messaging_profile_id(self, id: impl Into<String>) -> Telnyx`

Sends each message with the given messaging profile.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#193)

#### `pub fn from(self, from: impl Into<String>) -> Telnyx`

Sends each message from the given number, short code, or sender ID, in place of `SMS_FROM`. A message’s own `from` value still takes precedence.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#200)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> Telnyx`

Sends requests to another origin, such as a proxy.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Telnyx"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#140)

### `impl Clone for Telnyx`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#140)

#### `fn clone(&self) -> Telnyx`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Telnyx"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#206)

### `impl Debug for Telnyx`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#207)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CTelnyx%3E-for-SenderConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#218)

### `impl From<Telnyx> for SenderConfig`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#219)

#### `fn from(sender: Telnyx) -> SenderConfig`

Converts to this type from the input type.
