> Laravel Rust 0.1.4 · `laravel::slack::Element` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Element.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#242)

[laravel](../index.md)::[slack](index.md)

# Struct Element 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#242)

``` rust
pub struct Element(/* private fields */);
```

A button, menu, or image in an actions block or beside a section’s text.

[`Button`](struct.Button.md "struct laravel::slack::Button"), [`Select`](struct.Select.md "struct laravel::slack::Select"), [`Overflow`](struct.Overflow.md "struct laravel::slack::Overflow"), [`UsersSelect`](struct.UsersSelect.md "struct laravel::slack::UsersSelect"), [`ConversationsSelect`](struct.ConversationsSelect.md "struct laravel::slack::ConversationsSelect"), and [`Image`](struct.Image.md "struct laravel::slack::Image") convert into an `Element`. Only a section shows an image element.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#241)

### `impl Clone for Element`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#241)

#### `fn clone(&self) -> Element`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#241)

### `impl Debug for Element`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#241)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CButton%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#267)

### `impl From<Button> for Element`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#268)

#### `fn from(button: Button) -> Element`

Converts to this type from the input type.

<a id="impl-From%3CConversationsSelect%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#291)

### `impl From<ConversationsSelect> for Element`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#292)

#### `fn from(select: ConversationsSelect) -> Element`

Converts to this type from the input type.

<a id="impl-From%3CImage%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#297)

### `impl From<Image> for Element`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#298)

#### `fn from(image: Image) -> Element`

Converts to this type from the input type.

<a id="impl-From%3COverflow%3CA%3E%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#279)

### impl\<A\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Overflow](struct.Overflow.md)\<A\>\> for [Element](struct.Element.md)

where A: [Action](trait.Action.md),

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#280)

#### `fn from(overflow: Overflow<A>) -> Element`

Converts to this type from the input type.

<a id="impl-From%3CSelect%3CA%3E%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#273)

### impl\<A\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Select](struct.Select.md)\<A\>\> for [Element](struct.Element.md)

where A: [Action](trait.Action.md),

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#274)

#### `fn from(select: Select<A>) -> Element`

Converts to this type from the input type.

<a id="impl-From%3CUsersSelect%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#285)

### `impl From<UsersSelect> for Element`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#286)

#### `fn from(select: UsersSelect) -> Element`

Converts to this type from the input type.
