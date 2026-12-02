> Laravel Rust 0.1.4 · `laravel::slack::Overflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Overflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#558)

[laravel](../index.md)::[slack](index.md)

# Struct Overflow 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#558)

``` rust
pub struct Overflow<A> { /* private fields */ }
```

An overflow menu, which is a “⋯” button that opens a short list of options.

Each option dispatches an action of type `A`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Overflow%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#563)

### impl\<A\> [Overflow](struct.Overflow.md)\<A\>

where A: [Action](trait.Action.md),

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#568)

#### `pub fn new() -> Overflow<A>`

Create an empty menu.

Add one to five options before you send the message.

<a id="method.option"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#577)

#### `pub fn option(self, label: impl Into<String>, action: A) -> Overflow<A>`

Add an option with this label.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Overflow%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#557)

### impl\<A\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Overflow](struct.Overflow.md)\<A\>

where A: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#557)

#### `fn clone(&self) -> Overflow<A>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Overflow%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#557)

### impl\<A\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Overflow](struct.Overflow.md)\<A\>

where A: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#557)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Overflow%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#583)

### impl\<A\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Overflow](struct.Overflow.md)\<A\>

where A: [Action](trait.Action.md),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#584)

#### `fn default() -> Overflow<A>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3COverflow%3CA%3E%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#279)

### impl\<A\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Overflow](struct.Overflow.md)\<A\>\> for [Element](struct.Element.md)

where A: [Action](trait.Action.md),

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#280)

#### `fn from(overflow: Overflow<A>) -> Element`

Converts to this type from the input type.
