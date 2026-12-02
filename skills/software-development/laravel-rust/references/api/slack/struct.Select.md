> Laravel Rust 0.1.4 · `laravel::slack::Select` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Select.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#532)

[laravel](../index.md)::[slack](index.md)

# Struct Select 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#532)

``` rust
pub struct Select<A> { /* private fields */ }
```

A menu of options, each of which dispatches an action of type `A` when someone picks it.

``` rust
use laravel::slack::Select;

let priority = Select::new("Priority")
    .option("Low", SetPriority { incident: 7, level: Level::Low })
    .option("High", SetPriority { incident: 7, level: Level::High });
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Select%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#537)

### impl\<A\> [Select](struct.Select.md)\<A\>

where A: [Action](trait.Action.md),

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#539)

#### `pub fn new(placeholder: impl Into<String>) -> Select<A>`

Create a menu that shows this placeholder until someone picks an option.

<a id="method.option"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#548)

#### `pub fn option(self, label: impl Into<String>, action: A) -> Select<A>`

Add an option with this label.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Select%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#531)

### impl\<A\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Select](struct.Select.md)\<A\>

where A: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#531)

#### `fn clone(&self) -> Select<A>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Select%3CA%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#531)

### impl\<A\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Select](struct.Select.md)\<A\>

where A: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#531)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CSelect%3CA%3E%3E-for-Element"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#273)

### impl\<A\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Select](struct.Select.md)\<A\>\> for [Element](struct.Element.md)

where A: [Action](trait.Action.md),

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#274)

#### `fn from(select: Select<A>) -> Element`

Converts to this type from the input type.
