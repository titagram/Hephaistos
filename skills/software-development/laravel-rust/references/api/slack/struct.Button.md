> Laravel Rust 0.1.4 · `laravel::slack::Button` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Button.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#358)

[laravel](../index.md)::[slack](index.md)

# Struct Button 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#358)

``` rust
pub struct Button { /* private fields */ }
```

A button that opens a URL or runs an [`Action`](trait.Action.md "trait laravel::slack::Action") when someone clicks it.

``` rust
use laravel::slack::Button;

let view = Button::link("View invoice", "https://forge.test/invoices/42").primary();
let refund = Button::action("Refund", Refund { invoice: 42 }).danger().confirm("Refund $1,200?");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Button"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#365)

### `impl Button`

<a id="method.link"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#367)

#### `pub fn link(label: impl Into<String>, url: impl Into<String>) -> Button`

Create a button that opens this URL in the browser.

<a id="method.action"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#377)

#### `pub fn action<A>(label: impl Into<String>, action: A) -> Button`

where A: [Action](trait.Action.md),

Create a button that dispatches this [`Action`](trait.Action.md "trait laravel::slack::Action") when someone clicks it.

<a id="method.primary"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#390)

#### `pub const fn primary(self) -> Button`

Show the button in green, for the action you expect the user to take.

Use this style for at most one button in a block.

<a id="method.danger"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#397)

#### `pub const fn danger(self) -> Button`

Show the button in red, for an action that destroys something.

<a id="method.confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#406)

#### `pub fn confirm(self, confirm: impl Into<Confirm>) -> Button`

Ask for confirmation before the click takes effect.

Pass a question as a string, or a [`Confirm`](struct.Confirm.md "struct laravel::slack::Confirm") dialog.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Button"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#357)

### `impl Clone for Button`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#357)

#### `fn clone(&self) -> Button`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Button"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#357)

### `impl Debug for Button`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#357)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CButton%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#267)

### `impl From<Button> for Element`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#268)

#### `fn from(button: Button) -> Element`

Converts to this type from the input type.
