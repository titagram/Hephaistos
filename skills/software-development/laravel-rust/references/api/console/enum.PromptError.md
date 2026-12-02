> Laravel Rust 0.1.4 · `laravel::console::PromptError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/enum.PromptError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#24)

[laravel](../index.md)::[console](index.md)

# Enum PromptError 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#24)

``` rust
#[non_exhaustive]pub enum PromptError {
    Cancelled,
    NonInteractive(String),
    InvalidChoice {
        question: String,
        reason: String,
    },
    InvalidAnswer {
        question: String,
        reason: String,
    },
    InvalidConfiguration {
        question: String,
        reason: String,
    },
    Io(Error),
}
```

Why a prompt returned no answer.

A command that returns [`Cancelled`](#variant.Cancelled "variant laravel::console::PromptError::Cancelled") exits with status `130`. The other variants fail the command with status `1`.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Cancelled"></a>

### Cancelled

The user pressed Ctrl+C or Escape.

<a id="variant.NonInteractive"></a>

### NonInteractive([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The prompt has no default, and either there’s no terminal to ask on or `--no-interaction` is set. The variant holds the question.

<a id="variant.InvalidChoice"></a>

### InvalidChoice

A menu has no options or repeats a value, or its default or a test’s scripted answer isn’t one of its options.

<a id="variant.InvalidChoice.fields"></a>

#### Fields

<a id="variant.InvalidChoice.field.question"></a>

[§](#variant.InvalidChoice.field.question)`question: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The prompt’s question.

<a id="variant.InvalidChoice.field.reason"></a>

[§](#variant.InvalidChoice.field.reason)`reason: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

Why the choice is invalid.

<a id="variant.InvalidAnswer"></a>

### InvalidAnswer

A default or a test’s scripted answer failed validation.

<a id="variant.InvalidAnswer.fields"></a>

#### Fields

<a id="variant.InvalidAnswer.field.question"></a>

[§](#variant.InvalidAnswer.field.question)`question: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The prompt’s question.

<a id="variant.InvalidAnswer.field.reason"></a>

[§](#variant.InvalidAnswer.field.reason)`reason: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The validation error.

<a id="variant.InvalidConfiguration"></a>

### InvalidConfiguration

The prompt combines builder options that don’t work together, such as [`multiline`](struct.Prompt.md#method.multiline "method laravel::console::Prompt::multiline") and [`autocomplete`](struct.Prompt.md#method.autocomplete "method laravel::console::Prompt::autocomplete").

<a id="variant.InvalidConfiguration.fields"></a>

#### Fields

<a id="variant.InvalidConfiguration.field.question"></a>

[§](#variant.InvalidConfiguration.field.question)`question: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The prompt’s question.

<a id="variant.InvalidConfiguration.field.reason"></a>

[§](#variant.InvalidConfiguration.field.reason)`reason: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

Which options conflict.

<a id="variant.Io"></a>

### Io([Error](https://doc.rust-lang.org/nightly/core/io/error/struct.Error.html))

Reading or rendering the prompt failed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PromptError"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

### `impl Debug for PromptError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-PromptError"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

### `impl Display for PromptError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-PromptError"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

### `impl Error for PromptError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)

<a id="impl-From%3CError%3E-for-PromptError"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#60)

### `impl From<Error> for PromptError`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#22)

#### `fn from(source: Error) -> PromptError`

Converts to this type from the input type.
