> Laravel Rust 0.1.4 · `laravel::slack::Block` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Block.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#30)

[laravel](../index.md)::[slack](index.md)

# Struct Block 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#30)

``` rust
pub struct Block(/* private fields */);
```

One block of a [`Message`](struct.Message.md "struct laravel::slack::Message").

A block is a section, header, divider, image, context, or actions block, or a block you write as JSON.

A message adds most blocks with its own methods, such as [`section`](struct.Message.md#method.section "method laravel::slack::Message::section"). [`Message::block`](struct.Message.md#method.block "method laravel::slack::Message::block") adds any block, including a JSON block for a type that has no builder, such as `rich_text`:

``` rust
use laravel::slack::Message;
use serde_json::json;

let message = Message::new("Release notes").block(json!({
    "type": "rich_text",
    "elements": [{ "type": "rich_text_section", "elements": [{ "type": "text", "text": "v2.0" }] }],
}));
```

Laravel checks JSON blocks only against the limit on the number of blocks. When a message is read back from JSON, such as in a queue worker, it holds every block as JSON.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#29)

### `impl Clone for Block`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#29)

#### `fn clone(&self) -> Block`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#29)

### `impl Debug for Block`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#29)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CImage%3E-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#75)

### `impl From<Image> for Block`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#76)

#### `fn from(image: Image) -> Block`

Converts to this type from the input type.

<a id="impl-From%3CSection%3E-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#69)

### `impl From<Section> for Block`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#70)

#### `fn from(section: Section) -> Block`

Converts to this type from the input type.

<a id="impl-From%3CValue%3E-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#81)

### `impl From<Value> for Block`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#82)

#### `fn from(block: Value) -> Block`

Converts to this type from the input type.
