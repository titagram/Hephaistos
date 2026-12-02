> Laravel Rust 0.1.4 · `laravel::slack::ConversationsSelect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.ConversationsSelect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#643)

[laravel](../index.md)::[slack](index.md)

# Struct ConversationsSelect 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#643)

``` rust
pub struct ConversationsSelect(/* private fields */);
```

A menu of the workspace’s channels and conversations.

Picking a conversation dispatches the action, and [`Interaction::selected_conversation`](struct.Interaction.md#method.selected_conversation "method laravel::slack::Interaction::selected_conversation") returns the conversation’s ID.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ConversationsSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#653)

### `impl ConversationsSelect`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#656)

#### `pub fn new<A>(placeholder: impl Into<String>, action: A) -> ConversationsSelect`

where A: [Action](trait.Action.md),

Create a menu that shows this placeholder and dispatches the action when someone picks a conversation.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConversationsSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#642)

### `impl Clone for ConversationsSelect`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#642)

#### `fn clone(&self) -> ConversationsSelect`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConversationsSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#642)

### `impl Debug for ConversationsSelect`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#642)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CConversationsSelect%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#291)

### `impl From<ConversationsSelect> for Element`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#292)

#### `fn from(select: ConversationsSelect) -> Element`

Converts to this type from the input type.
