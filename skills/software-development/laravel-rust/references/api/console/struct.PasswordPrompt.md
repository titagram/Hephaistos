> Laravel Rust 0.1.4 · `laravel::console::PasswordPrompt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.PasswordPrompt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#278)

[laravel](../index.md)::[console](index.md)

# Struct PasswordPrompt 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#278)

``` rust
pub struct PasswordPrompt<'a> { /* private fields */ }
```

A prompt for masked text, from [`Console::password`](struct.Console.md#method.password "method laravel::console::Console::password").

Set its options, then await it for the answer or a [`PromptError`](enum.PromptError.md "enum laravel::console::PromptError"). A password prompt offers only `default`, `required`, and `validate`. Its `Debug` output leaves out the default and any scripted answers.

``` rust
let password = console.password("Password?").required(true).await?;
```

Multiline editing, placeholders, and autocomplete are only available on `ask`, so they don’t compile on a password prompt:

[ⓘ](struct.PasswordPrompt.md)

``` rust
console.password("Password?").multiline();
```

[ⓘ](struct.PasswordPrompt.md)

``` rust
console.password("Password?").placeholder("secret");
```

[ⓘ](struct.PasswordPrompt.md)

``` rust
console.password("Password?").autocomplete(["secret"]);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#288)

### impl\<'a\> [PasswordPrompt](struct.PasswordPrompt.md)\<'a\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#298)

#### `pub fn default(self, value: impl Into<String>) -> PasswordPrompt<'a>`

Use this password when the user presses Enter without typing, or when there’s no interaction. The prompt doesn’t show it.

<a id="method.required"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#305)

#### `pub const fn required(self, required: bool) -> PasswordPrompt<'a>`

Require a password that isn’t blank. Off by default.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#316)

#### `pub fn validate<F, E>(self, validator: F) -> PasswordPrompt<'a>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(&[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), E\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, E: [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html),

Check each password with a validator that returns an error message for a bad one.

On a terminal, the prompt shows the message and asks again. An invalid scripted answer fails the test, and an invalid default fails with [`PromptError::InvalidAnswer`](enum.PromptError.md#variant.InvalidAnswer "variant laravel::console::PromptError::InvalidAnswer"). Keep the password out of the message, because the prompt shows the message and errors carry it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#282)

### `impl Debug for PasswordPrompt<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#283)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#326)

### impl\<'a\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PasswordPrompt](struct.PasswordPrompt.md)\<'a\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#327)

#### `type Output = Result<String, PromptError>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#328)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PasswordPrompt<'a> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#330)

#### `fn into_future(self) -> <PasswordPrompt<'a> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
