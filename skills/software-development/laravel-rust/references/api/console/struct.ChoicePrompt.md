> Laravel Rust 0.1.4 · `laravel::console::ChoicePrompt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.ChoicePrompt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#98)

[laravel](../index.md)::[console](index.md)

# Struct ChoicePrompt 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#98)

``` rust
pub struct ChoicePrompt<'a, T> { /* private fields */ }
```

A menu that returns one option’s value, from [`Console::choice`](struct.Console.md#method.choice "method laravel::console::Console::choice").

Set its options, then await it for the value or a [`PromptError`](enum.PromptError.md "enum laravel::console::PromptError").

``` rust
use laravel::console::Choice;

#[derive(Clone, PartialEq, Eq)]
enum Environment {
    Production,
    Staging,
}

let environment = console
    .choice("Environment?", [
        Choice::new(Environment::Production, "Production"),
        Choice::new(Environment::Staging, "Staging"),
    ])
    .default(Environment::Staging)
    .searchable()
    .await?;

assert!(matches!(environment, Environment::Staging));
```

Multiline editing is only available on `ask`, so it doesn’t compile on a menu:

[ⓘ](struct.ChoicePrompt.md)

``` rust
console.choice("Queue?", ["default", "high"]).multiline();
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#139)

### impl\<'a, T\> [ChoicePrompt](struct.ChoicePrompt.md)\<'a, T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#156)

#### `pub fn default(self, value: impl Into<T>) -> ChoicePrompt<'a, T>`

Highlight the option with this value first, and return the value when there’s no interaction.

A value that isn’t one of the options fails with [`PromptError::InvalidChoice`](enum.PromptError.md#variant.InvalidChoice "variant laravel::console::PromptError::InvalidChoice").

<a id="method.searchable"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#163)

#### `pub const fn searchable(self) -> ChoicePrompt<'a, T>`

Let the user filter the options by typing part of a label.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#174)

#### `pub fn validate<F, E>(self, validator: F) -> ChoicePrompt<'a, T>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), E\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, E: [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html),

Check the selected value with a validator that returns an error message for a bad one.

On a terminal, the prompt shows the message and asks again. An invalid scripted answer fails the test, and an invalid default fails with [`PromptError::InvalidAnswer`](enum.PromptError.md#variant.InvalidAnswer "variant laravel::console::PromptError::InvalidAnswer").

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#188)

### impl\<T\> [ChoicePrompt](struct.ChoicePrompt.md)\<'\_, T\>

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.required"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#200)

#### `pub const fn required(self, required: bool) -> ChoicePrompt<'_, T>`

Reject a blank string value. Off by default.

Only menus of strings can hold blank values, so other menus don’t offer this method.

[ⓘ](struct.ChoicePrompt.md)

``` rust
use laravel::console::Choice;
console.choice("Records?", [Choice::new(10u64, "Taylor")]).required(true);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#127)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ChoicePrompt](struct.ChoicePrompt.md)\<'\_, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#128)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#261)

### impl\<'a, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [ChoicePrompt](struct.ChoicePrompt.md)\<'a, T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#262)

#### `type Output = Result<T, PromptError>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#263)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <ChoicePrompt<'a, T> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#265)

#### `fn into_future(self) -> <ChoicePrompt<'a, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
