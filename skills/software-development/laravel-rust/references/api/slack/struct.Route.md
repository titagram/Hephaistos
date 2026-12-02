> Laravel Rust 0.1.4 · `laravel::slack::Route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#29)

[laravel](../index.md)::[slack](index.md)

# Struct Route 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#29)

``` rust
pub struct Route(/* private fields */);
```

Where a notifiable receives Slack messages.

A route is either a channel that a bot token posts to or an incoming webhook.

``` rust
use laravel::slack::Route;

let ops = Route::channel("C0123ABCDEF");
let installed = Route::channel("C0123ABCDEF").token("xoxb-their-workspace");
let webhook = Route::webhook("https://hooks.slack.com/services/T0/B0/XXXX");
let parsed: Route = "https://hooks.slack.com/services/T0/B0/XXXX".into();
```

A string that starts with `https://` converts into a webhook, and any other string converts into a channel. Debug output never includes the token or the webhook’s URL.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#38)

### `impl Route`

<a id="method.channel"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#44)

#### `pub fn channel(channel: impl Into<String>) -> Route`

Post to this channel with `chat.postMessage`.

The channel may be a channel ID, as in `C0123ABCDEF`, a user ID for a direct message from the app, or a name, as in `#ops`. Slack recommends IDs, because an ID still works after the channel is renamed.

<a id="method.webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#54)

#### `pub fn webhook(url: impl Into<String>) -> Route`

Post to this incoming webhook URL.

The webhook posts to the channel that was chosen when the webhook was created.

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#63)

#### `pub fn token(self, token: impl Into<String>) -> Route`

Post with this bot token instead of `SLACK_BOT_TOKEN`, such as the token of a workspace that installed your app.

A webhook needs no token, so this method leaves a webhook route unchanged.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### `impl Clone for Route`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

#### `fn clone(&self) -> Route`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#90)

### `impl Debug for Route`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#91)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Route](struct.Route.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Route, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Eq-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### `impl Eq for Route`

<a id="impl-From%3C%26str%3E-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#74)

### `impl From<&str> for Route`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#75)

#### `fn from(route: &str) -> Route`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#80)

### `impl From<String> for Route`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#81)

#### `fn from(route: String) -> Route`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### `impl PartialEq for Route`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

#### `fn eq(&self, other: &Route) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### `impl Serialize for Route`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Route"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/channel.rs#28)

### `impl StructuralPartialEq for Route`
