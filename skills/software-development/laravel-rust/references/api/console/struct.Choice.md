> Laravel Rust 0.1.4 · `laravel::console::Choice` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Choice.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#33)

[laravel](../index.md)::[console](index.md)

# Struct Choice 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#33)

``` rust
pub struct Choice<T = String> { /* private fields */ }
```

A menu option for [`Console::choice`](struct.Console.md#method.choice "method laravel::console::Console::choice") and [`Console::multiselect`](struct.Console.md#method.multiselect "method laravel::console::Console::multiselect").

An option has the value the prompt returns, the label it shows, and an optional hint. The value may be any `Clone + Eq + Send + 'static` type, such as an enum, without converting it to a string. Use an owned `String` for labels built at runtime. A plain string passed as an option is both its value and its label. Defaults, validators, and scripted answers take the value.

``` rust
use laravel::console::Choice;

let environment = console
    .choice("Environment?", [
        Choice::new("production", "Production").hint("Live customer traffic"),
        Choice::new("staging", "Staging").hint("Testing environment"),
    ])
    .default("staging")
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Choice%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#39)

### impl\<T\> [Choice](struct.Choice.md)\<T\>

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#41)

#### `pub fn new(value: T, label: impl Into<String>) -> Choice<T>`

An option that returns `value` and shows `label`.

<a id="method.hint"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#51)

#### `pub fn hint(self, hint: impl Into<String>) -> Choice<T>`

Show a hint next to the option’s label.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Choice%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#32)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Choice](struct.Choice.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#32)

#### `fn clone(&self) -> Choice<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Choice%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#32)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Choice](struct.Choice.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#32)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CS%3E-for-Choice"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#57)

### impl\<S\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<S\> for [Choice](struct.Choice.md)

where S: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#58)

#### `fn from(value: S) -> Choice`

Converts to this type from the input type.
