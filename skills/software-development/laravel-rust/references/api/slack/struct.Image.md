> Laravel Rust 0.1.4 · `laravel::slack::Image` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Image.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#174)

[laravel](../index.md)::[slack](index.md)

# Struct Image 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#174)

``` rust
pub struct Image { /* private fields */ }
```

An image, shown as a block of its own or beside the text of a section or context block.

``` rust
use laravel::slack::{Image, Message};

let message = Message::new("Today's traffic").block(Image::new("https://forge.test/chart.png", "Traffic").title("Today"));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Image"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#180)

### `impl Image`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#182)

#### `pub fn new(url: impl Into<String>, alt_text: impl Into<String>) -> Image`

Create an image from its public URL and alternative text for screen readers.

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#194)

#### `pub fn title(self, title: impl Into<String>) -> Image`

Show a title above the image.

Only an image block shows a title.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Image"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#173)

### `impl Clone for Image`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#173)

#### `fn clone(&self) -> Image`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Image"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#173)

### `impl Debug for Image`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#173)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CImage%3E-for-Block"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#75)

### `impl From<Image> for Block`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#76)

#### `fn from(image: Image) -> Block`

Converts to this type from the input type.

<a id="impl-From%3CImage%3E-for-ContextElement"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#231)

### `impl From<Image> for ContextElement`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#232)

#### `fn from(image: Image) -> ContextElement`

Converts to this type from the input type.

<a id="impl-From%3CImage%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#297)

### `impl From<Image> for Element`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#298)

#### `fn from(image: Image) -> Element`

Converts to this type from the input type.
