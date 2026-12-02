> Laravel Rust 0.1.4 · `laravel::slack::Interaction` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Interaction.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#58)

[laravel](../index.md)::[slack](index.md)

# Struct Interaction 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#58)

``` rust
pub struct Interaction { /* private fields */ }
```

A use of a button or menu, with the person who used it and the message it was in.

An action receives the interaction in `handle`, and may reply through it. Replies go through the interaction’s response URL, which accepts up to 5 replies within 30 minutes.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Interaction"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#68)

### `impl Interaction`

<a id="method.user_id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#71)

#### `pub fn user_id(&self) -> &str`

The Slack ID of the user who clicked, as in `U0123ABC`.

<a id="method.team_id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#77)

#### `pub fn team_id(&self) -> Option<&str>`

The Slack ID of the user’s workspace, as in `T0123ABC`.

<a id="method.channel_id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#83)

#### `pub fn channel_id(&self) -> &str`

The ID of the channel the message is in, as in `C0123ABC`.

<a id="method.message_ts"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#91)

#### `pub fn message_ts(&self) -> &str`

The timestamp, or `ts`, of the message that holds the button or menu.

Together with [`channel_id`](#method.channel_id "method laravel::slack::Interaction::channel_id"), the timestamp identifies the message.

<a id="method.selected_user"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#97)

#### `pub fn selected_user(&self) -> Option<&str>`

The user picked from a [`UsersSelect`](struct.UsersSelect.md "struct laravel::slack::UsersSelect").

<a id="method.selected_conversation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#103)

#### `pub fn selected_conversation(&self) -> Option<&str>`

The conversation picked from a [`ConversationsSelect`](struct.ConversationsSelect.md "struct laravel::slack::ConversationsSelect").

<a id="method.reply"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#113)

#### `pub async fn reply(&self, message: impl Into<Message>) -> Result<(), Error>`

Reply with a message that only the user who clicked can see.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the message breaks Slack’s limits or Slack refuses the reply, such as after 30 minutes.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#127)

#### `pub async fn update(&self, message: impl Into<Message>) -> Result<(), Error>`

Replace the message that holds the button or menu with this message.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the message breaks Slack’s limits or Slack refuses the update.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#139)

#### `pub async fn delete(&self) -> Result<(), Error>`

Delete the message that holds the button or menu.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when Slack refuses to delete the message.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Interaction"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

### `impl Clone for Interaction`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

#### `fn clone(&self) -> Interaction`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Interaction"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#168)

### `impl Debug for Interaction`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#169)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Interaction](struct.Interaction.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Interaction, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Serialize-for-Interaction"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

### `impl Serialize for Interaction`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/interaction.rs#57)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
