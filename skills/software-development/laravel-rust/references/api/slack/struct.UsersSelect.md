> Laravel Rust 0.1.4 · `laravel::slack::UsersSelect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.UsersSelect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#635)

[laravel](../index.md)::[slack](index.md)

# Struct UsersSelect 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#635)

``` rust
pub struct UsersSelect(/* private fields */);
```

A menu of the workspace’s users.

Picking a user dispatches the action, and [`Interaction::selected_user`](struct.Interaction.md#method.selected_user "method laravel::slack::Interaction::selected_user") returns the user’s ID.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-UsersSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#645)

### `impl UsersSelect`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#648)

#### `pub fn new<A>(placeholder: impl Into<String>, action: A) -> UsersSelect`

where A: [Action](trait.Action.md),

Create a menu that shows this placeholder and dispatches the action when someone picks a user.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-UsersSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#634)

### `impl Clone for UsersSelect`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#634)

#### `fn clone(&self) -> UsersSelect`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-UsersSelect"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#634)

### `impl Debug for UsersSelect`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#634)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CUsersSelect%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#285)

### `impl From<UsersSelect> for Element`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#286)

#### `fn from(select: UsersSelect) -> Element`

Converts to this type from the input type.
