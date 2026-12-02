> Laravel Rust 0.1.4 · `laravel::slack::Markdown` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Markdown.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#22)

[laravel](../index.md)::[slack](index.md)

# Struct Markdown 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#22)

``` rust
pub struct Markdown(/* private fields */);
```

Text in Slack’s markdown, `mrkdwn`, that Laravel sends as it is.

Laravel escapes every other string that a message takes, so a user named `<!channel>` can’t notify a whole channel. [`markdown!`](macro.markdown.md "macro laravel::slack::markdown"), [`mention`](fn.mention.md "fn laravel::slack::mention"), [`link`](fn.link.md "fn laravel::slack::link"), and [`date`](fn.date.md "fn laravel::slack::date") return `Markdown`. For markup you write yourself, use [`Markdown::raw`](#method.raw "associated function laravel::slack::Markdown::raw"):

``` rust
use laravel::slack::{self, Markdown};

let deployed = slack::markdown!("*{}* deployed {}", "Taylor", slack::link("https://forge.test/sites/1", "forge.test"));
let alert = Markdown::raw("<!here> The deploy failed.");

assert_eq!(deployed.as_str(), "*Taylor* deployed <https://forge.test/sites/1|forge.test>");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#24)

### `impl Markdown`

<a id="method.raw"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#28)

#### `pub fn raw(markup: impl Into<String>) -> Markdown`

Wrap markup to send as it is, such as `<!here>`.

Never pass text that users wrote to this method.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#34)

#### `pub fn as_str(&self) -> &str`

The markup as a string.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl Clone for Markdown`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

#### `fn clone(&self) -> Markdown`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl Debug for Markdown`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl Default for Markdown`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

#### `fn default() -> Markdown`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl Eq for Markdown`

<a id="impl-IntoMarkdown-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#66)

### `impl IntoMarkdown for Markdown`

<a id="method.into_markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#67)

#### `fn into_markdown(self) -> Markdown`

The value as Slack markdown.

<a id="impl-IntoMarkdown-for-%26Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#76)

### `impl IntoMarkdown for &Markdown`

<a id="method.into_markdown-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#77)

#### `fn into_markdown(self) -> Markdown`

The value as Slack markdown.

<a id="impl-PartialEq-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl PartialEq for Markdown`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

#### `fn eq(&self, other: &Markdown) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#21)

### `impl StructuralPartialEq for Markdown`
