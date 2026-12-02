> Laravel Rust 0.1.4 · `laravel::slack::Message` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Message.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#34)

[laravel](../index.md)::[slack](index.md)

# Struct Message 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#34)

``` rust
pub struct Message { /* private fields */ }
```

A Slack message, with its text and the [Block Kit](https://docs.slack.dev/block-kit) blocks that lay it out.

A message also holds options, such as the thread it replies in.

``` rust
use laravel::slack::{self, Button, Message, Section};

let message = Message::new("Invoice #42 was paid")
    .header("Invoice paid")
    .section(Section::new(slack::markdown!("*{}* paid invoice *#42*.", "Taylor")).field("Amount", "$1,200"))
    .divider()
    .actions([Button::link("View invoice", "https://forge.test/invoices/42").primary()])
    .context(["Sent by Forge"]);
```

Slack shows the text in notifications and reads it to screen readers, so the text should say what the blocks say. Laravel escapes markdown text, such as the message’s text and a section’s text, unless it’s [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown"). Slack doesn’t read plain text, such as headers and button labels, as markup. The message serializes to the JSON that Slack’s API takes.

A send checks the message against Slack’s limits, such as 50 blocks and 3,000 characters of section text. If the message breaks any limit, the send fails with every problem it found, before it posts anything.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#40)

### `impl Message`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#44)

#### `pub fn new(text: impl IntoMarkdown) -> Message`

Create a message with this text and no blocks.

A message with empty text fails the send.

<a id="method.block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#53)

#### `pub fn block(self, block: impl Into<Block>) -> Message`

Add a block, such as a [`Section`](struct.Section.md "struct laravel::slack::Section"), an [`Image`](struct.Image.md "struct laravel::slack::Image"), or a JSON block.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#60)

#### `pub fn header(self, text: impl Into<String>) -> Message`

Add a header block, which shows up to 150 characters of plain text in a large bold font.

<a id="method.section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#66)

#### `pub fn section(self, section: impl Into<Section>) -> Message`

Add a section block, from a [`Section`](struct.Section.md "struct laravel::slack::Section") or from the text for one.

<a id="method.divider"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#72)

#### `pub fn divider(self) -> Message`

Add a divider, which draws a line between blocks.

<a id="method.image"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#78)

#### `pub fn image( self, url: impl Into<String>, alt_text: impl Into<String>, ) -> Message`

Add an image block from the image’s public URL and its alternative text.

<a id="method.context"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#87)

#### `pub fn context(self, elements: impl Elements<ContextElement>) -> Message`

Add a context block, which shows small text and images, such as who sent the message.

Laravel escapes the text unless it’s [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown"). To mix text and images, pass a tuple, as in `(Image::new(..), "Deployed by Taylor")`.

<a id="method.actions"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#95)

#### `pub fn actions(self, elements: impl Elements<Element>) -> Message`

Add an actions block, which shows [buttons](struct.Button.md "struct laravel::slack::Button") and menus side by side.

To mix buttons and menus, pass a tuple, as in `(Button::link(..), Select::new(..))`.

<a id="method.thread"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#101)

#### `pub fn thread(self, ts: impl Into<String>) -> Message`

Reply in the thread of the message whose timestamp, or `ts`, is this value.

<a id="method.reply_broadcast"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#107)

#### `pub fn reply_broadcast(self) -> Message`

Show a threaded reply in the channel as well as in the thread.

<a id="method.username"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#115)

#### `pub fn username(self, username: impl Into<String>) -> Message`

Post under this name instead of the app’s name.

The app needs the `chat:write.customize` scope. Webhooks ignore this option.

<a id="method.icon_emoji"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#123)

#### `pub fn icon_emoji(self, emoji: impl Into<String>) -> Message`

Post with this emoji as the icon, as in `:rocket:`.

The app needs the `chat:write.customize` scope.

<a id="method.icon_url"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#131)

#### `pub fn icon_url(self, url: impl Into<String>) -> Message`

Post with the image at this URL as the icon.

The app needs the `chat:write.customize` scope.

<a id="method.unfurl_links"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#137)

#### `pub fn unfurl_links(self, unfurl: bool) -> Message`

Whether Slack previews the links in the message.

<a id="method.unfurl_media"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#143)

#### `pub fn unfurl_media(self, unfurl: bool) -> Message`

Whether Slack previews the media in the message.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#149)

#### `pub fn text(&self) -> &str`

The message’s text, after escaping.

<a id="method.builder_url"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#157)

#### `pub fn builder_url(&self) -> String`

A link to Slack’s Block Kit Builder that previews the message’s blocks.

Use it while you design a message, as in `dbg!(message.builder_url())`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

### `impl Clone for Message`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

#### `fn clone(&self) -> Message`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

### `impl Debug for Message`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

### `impl Default for Message`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#33)

#### `fn default() -> Message`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#188)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Message](struct.Message.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#189)

#### `fn deserialize<D>( deserializer: D, ) -> Result<Message, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-From%3CT%3E-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#208)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for [Message](struct.Message.md)

where T: [IntoMarkdown](trait.IntoMarkdown.md),

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#209)

#### `fn from(text: T) -> Message`

Converts to this type from the input type.

<a id="impl-Serialize-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#182)

### `impl Serialize for Message`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/message.rs#183)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
