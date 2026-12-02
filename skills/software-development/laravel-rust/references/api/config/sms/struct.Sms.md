> Laravel Rust 0.1.4 · `laravel::config::sms::Sms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/sms/struct.Sms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#41)

[laravel](../../index.md)::[config](../index.md)::[sms](index.md)

# Struct Sms 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#41)

``` rust
pub struct Sms {
    pub default: String,
    pub from: Option<String>,
    pub queue_connection: Option<String>,
    pub queue: Option<String>,
    pub senders: BTreeMap<String, SenderConfig>,
}
```

The default `from` number and the named SMS senders.

| Field              | Variable               | Default                              |
|--------------------|------------------------|--------------------------------------|
| `default`          | `SMS_SENDER`           | `log`                                |
| `from`             | `SMS_FROM`             | None                                 |
| `queue_connection` | `SMS_QUEUE_CONNECTION` | The default queue connection         |
| `queue`            | `SMS_QUEUE`            | The queue connection’s default queue |
| `senders`          |                        | `telnyx` and `log`                   |

The `telnyx` sender reads `TELNYX_KEY`, or `TELNYX_API_KEY` when `TELNYX_KEY` isn’t set, and `TELNYX_MESSAGING_PROFILE_ID`. Reading the configuration doesn’t contact Telnyx.

``` rust
use laravel::config::sms::{Sms, Telnyx};
use laravel::config::{self, Env};

#[config::section]
fn sms(env: &Env) -> Sms {
    let mut sms = Sms::from_env(env);

    sms.add_sender(
        "alerts",
        Telnyx::new("KEY_ALERTS").messaging_profile_id("40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61"),
    );

    sms
}
```

<a id="fields"></a>

## Fields

<a id="structfield.default"></a>

[§](#structfield.default)`default: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the sender that [`laravel::sms`](../../sms/index.md) uses when a send doesn’t name one.

<a id="structfield.from"></a>

[§](#structfield.from)`from: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The number or sender ID that messages come from, unless the sender or the message sets its own `from` value.

<a id="structfield.queue_connection"></a>

[§](#structfield.queue_connection)`queue_connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue connection for queued messages, or `None` for the default queue connection.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queue for queued messages, or `None` for the queue connection’s default queue.

<a id="structfield.senders"></a>

[§](#structfield.senders)`senders: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>SenderConfig</code>](enum.SenderConfig.md)`>`

The senders, keyed by name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#71)

### `impl Sms`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#73)

#### `pub fn from_env(env: &Env) -> Sms`

Reads the section from the environment, starting from its defaults.

<a id="method.add_sender"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#95)

#### `pub fn add_sender( &mut self, name: impl Into<String>, sender: impl Into<SenderConfig>, ) -> &mut Sms`

Adds a named sender, replacing any sender with the same name.

``` rust
use laravel::config::sms::{Sms, Telnyx};

let mut sms = Sms::default();
sms.add_sender("marketing", Telnyx::new("KEY_MARKETING"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#40)

### `impl Clone for Sms`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#40)

#### `fn clone(&self) -> Sms`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#40)

### `impl Debug for Sms`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#55)

### `impl Default for Sms`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#56)

#### `fn default() -> Sms`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
