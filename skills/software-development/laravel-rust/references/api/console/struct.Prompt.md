> Laravel Rust 0.1.4 · `laravel::console::Prompt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Prompt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#122)

[laravel](../index.md)::[console](index.md)

# Struct Prompt 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#122)

``` rust
pub struct Prompt<'a, T> { /* private fields */ }
```

A text or confirmation prompt from [`Console::ask`](struct.Console.md#method.ask "method laravel::console::Console::ask") or [`Console::confirm`](struct.Console.md#method.confirm "method laravel::console::Console::confirm").

Set its options, then await it for the answer or a [`PromptError`](enum.PromptError.md "enum laravel::console::PromptError"). Passwords use [`PasswordPrompt`](struct.PasswordPrompt.md "struct laravel::console::PasswordPrompt"), and menus use [`ChoicePrompt`](struct.ChoicePrompt.md "struct laravel::console::ChoicePrompt") and [`MultiselectPrompt`](struct.MultiselectPrompt.md "struct laravel::console::MultiselectPrompt").

Prompts write to stderr and read input on a blocking thread. If you drop the future early, that thread keeps waiting for input. Without a terminal, or with `--no-interaction`, the prompt returns its default, or fails with [`PromptError::NonInteractive`](enum.PromptError.md#variant.NonInteractive "variant laravel::console::PromptError::NonInteractive") if it has none. Tests answer prompts with scripted answers. The prompt validates defaults and scripted answers in the same way as typed answers.

Ctrl+C cancels the prompt. Escape hides autocomplete suggestions when they’re visible, opens the preview of multiline text, or otherwise cancels the prompt. A command that returns [`PromptError::Cancelled`](enum.PromptError.md#variant.Cancelled "variant laravel::console::PromptError::Cancelled") exits with status `130`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#134)

### impl\<'a, T\> [Prompt](struct.Prompt.md)\<'a, T\>

where T: 'static,

<a id="method.required"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#153)

#### `pub const fn required(self, required: bool) -> Prompt<'a, T>`

Require text that isn’t blank, or a “Yes” answer to a confirmation. Off by default.

``` rust
let name = console.ask("Name?").required(true).await?;

console.confirm("Do you accept the terms?").required(true).await?;
```

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#174)

#### `pub fn validate<F, E>(self, validator: F) -> Prompt<'a, T>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), E\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, E: [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html),

Check each answer with a validator that returns an error message for a bad one.

On a terminal, the prompt shows the message and asks again. An invalid scripted answer fails the test, and an invalid default fails with [`PromptError::InvalidAnswer`](enum.PromptError.md#variant.InvalidAnswer "variant laravel::console::PromptError::InvalidAnswer").

``` rust
let email = console
    .ask("Email?")
    .validate(|email: &String| {
        if email.contains('@') { Ok(()) } else { Err("Enter a valid email address.") }
    })
    .await?;
```

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#184)

### `impl Prompt<'_, String>`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#191)

#### `pub fn default(self, value: impl Into<String>) -> Prompt<'_, String>`

Use this answer when the user presses Enter without typing, or when there’s no interaction.

<a id="method.multiline"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#208)

#### `pub const fn multiline(self) -> Prompt<'_, String>`

Accept several lines of text.

Enter inserts a newline. Escape opens a preview, where Enter submits the text and typing resumes editing. Combining it with [`autocomplete`](#method.autocomplete "method laravel::console::Prompt::autocomplete") fails with [`PromptError::InvalidConfiguration`](enum.PromptError.md#variant.InvalidConfiguration "variant laravel::console::PromptError::InvalidConfiguration").

``` rust
let description = console.ask("Description?").multiline().required(true).await?;
```

<a id="method.placeholder"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#221)

#### `pub fn placeholder(self, placeholder: impl Into<String>) -> Prompt<'_, String>`

Show a hint in the input while it’s empty. The hint isn’t a default answer.

``` rust
let email = console.ask("Email?").placeholder("you@example.com").await?;
```

<a id="method.autocomplete"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#230)

#### `pub fn autocomplete(self, suggestions: impl Suggest) -> Prompt<'_, String>`

Suggest answers from an array, a vector, or a closure, as [`Suggest`](trait.Suggest.md "trait laravel::console::Suggest") describes.

The Down key selects a suggestion, Tab accepts it, and Enter submits the answer.

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#335)

### `impl Prompt<'_, bool>`

<a id="method.default-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#342)

#### `pub const fn default(self, value: bool) -> Prompt<'_, bool>`

Use this answer when the user presses Enter, or when there’s no interaction.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#128)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Prompt](struct.Prompt.md)\<'\_, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#129)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#236)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Prompt](struct.Prompt.md)\<'a, [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#237)

#### `type Output = Result<String, PromptError>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#238)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <Prompt<'a, String> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#240)

#### `fn into_future(self) -> <Prompt<'a, String> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#348)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Prompt](struct.Prompt.md)\<'a, [bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html)\>

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#349)

#### `type Output = Result<bool, PromptError>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#350)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <Prompt<'a, bool> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#352)

#### `fn into_future(self) -> <Prompt<'a, bool> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
