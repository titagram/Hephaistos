> Laravel Rust 0.1.4 · `laravel::slack::Section` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Section.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#102)

[laravel](../index.md)::[slack](index.md)

# Struct Section 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#102)

``` rust
pub struct Section { /* private fields */ }
```

A section block, which shows markdown text and up to ten fields in two columns.

A section may also show an accessory, such as a button, beside its text.

``` rust
use laravel::slack::{Button, Section};

let section = Section::new("Invoice #42 is paid.")
    .field("Amount", "$1,200")
    .field("Plan", "Pro")
    .accessory(Button::link("View", "https://forge.test/invoices/42"));
```

Laravel escapes the text and field values unless they’re [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#108)

### `impl Section`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#110)

#### `pub fn new(text: impl IntoMarkdown) -> Section`

Create a section with this text.

<a id="method.field"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#119)

#### `pub fn field( self, label: impl IntoMarkdown, value: impl IntoMarkdown, ) -> Section`

Add a field, which shows the label in bold with the value under it.

<a id="method.fields"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#131)

#### `pub fn fields<L, V>(self, fields: impl IntoIterator<Item = (L, V)>) -> Section`

where L: [IntoMarkdown](trait.IntoMarkdown.md), V: [IntoMarkdown](trait.IntoMarkdown.md),

Add a field for each label and value, as in `.fields([("Amount", total), ("Plan", plan)])`.

<a id="method.accessory"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#139)

#### `pub fn accessory(self, accessory: impl Into<Element>) -> Section`

Show a button, menu, or image beside the text.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

### `impl Clone for Section`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

#### `fn clone(&self) -> Section`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

### `impl Debug for Section`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

### `impl Default for Section`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#101)

#### `fn default() -> Section`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3CSection%3E-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#69)

### `impl From<Section> for Block`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#70)

#### `fn from(section: Section) -> Block`

Converts to this type from the input type.

<a id="impl-From%3CT%3E-for-Section"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#160)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<T\> for [Section](struct.Section.md)

where T: [IntoMarkdown](trait.IntoMarkdown.md),

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#161)

#### `fn from(text: T) -> Section`

Converts to this type from the input type.
