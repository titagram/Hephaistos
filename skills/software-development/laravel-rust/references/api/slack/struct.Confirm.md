> Laravel Rust 0.1.4 · `laravel::slack::Confirm` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Confirm.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#454)

[laravel](../index.md)::[slack](index.md)

# Struct Confirm 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#454)

``` rust
pub struct Confirm { /* private fields */ }
```

The confirmation dialog that a [`Button`](struct.Button.md "struct laravel::slack::Button") shows before its click takes effect.

``` rust
use laravel::slack::Confirm;

let confirm = Confirm::new("Refund $1,200 to Taylor?").title("Refund").confirm("Refund").deny("Keep");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#461)

### `impl Confirm`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#464)

#### `pub fn new(text: impl Into<String>) -> Confirm`

A dialog asking this question, titled “Are you sure?”, with “Confirm” and “Cancel” buttons.

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#475)

#### `pub fn title(self, title: impl Into<String>) -> Confirm`

Set the dialog’s title.

<a id="method.confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#482)

#### `pub fn confirm(self, label: impl Into<String>) -> Confirm`

Set the label of the button that confirms.

<a id="method.deny"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#489)

#### `pub fn deny(self, label: impl Into<String>) -> Confirm`

Set the label of the button that cancels.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#453)

### `impl Clone for Confirm`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#453)

#### `fn clone(&self) -> Confirm`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#453)

### `impl Debug for Confirm`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#453)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-Confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#504)

### `impl From<&str> for Confirm`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#505)

#### `fn from(text: &str) -> Confirm`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#510)

### `impl From<String> for Confirm`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#511)

#### `fn from(text: String) -> Confirm`

Converts to this type from the input type.
