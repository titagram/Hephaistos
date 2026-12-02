> Laravel Rust 0.1.4 · `laravel::console::MultiselectPrompt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.MultiselectPrompt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#122)

[laravel](../index.md)::[console](index.md)

# Struct MultiselectPrompt 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#122)

``` rust
pub struct MultiselectPrompt<'a, T> { /* private fields */ }
```

A menu that returns the values of any number of options in menu order, from [`Console::multiselect`](struct.Console.md#method.multiselect "method laravel::console::Console::multiselect").

Set its options, then await it for the values or a [`PromptError`](enum.PromptError.md "enum laravel::console::PromptError").

``` rust
use laravel::console::Choice;

let user_ids = console
    .multiselect("Users?", [Choice::new(10u64, "Taylor"), Choice::new(20u64, "Jess")])
    .default([20u64])
    .required(true)
    .await?;

assert_eq!(user_ids, [20]);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#207)

### impl\<'a, T\> [MultiselectPrompt](struct.MultiselectPrompt.md)\<'a, T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#221)

#### `pub fn default<I, S>(self, values: I) -> MultiselectPrompt<'a, T>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

Select the options with these values first, and return the values when there’s no interaction.

An empty iterator selects none. A value that isn’t one of the options, or that repeats, fails with [`PromptError::InvalidChoice`](enum.PromptError.md#variant.InvalidChoice "variant laravel::console::PromptError::InvalidChoice").

<a id="method.searchable"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#232)

#### `pub const fn searchable(self) -> MultiselectPrompt<'a, T>`

Let the user filter the options by typing part of a label.

<a id="method.required"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#239)

#### `pub const fn required(self, required: bool) -> MultiselectPrompt<'a, T>`

Require at least one selection. Off by default.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#251)

#### `pub fn validate<F, E>(self, validator: F) -> MultiselectPrompt<'a, T>`

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(&[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)) -\> [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html), E\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, E: [ToString](https://doc.rust-lang.org/nightly/alloc/string/trait.ToString.html),

Check the selected values, in menu order, with a validator that returns an error message for a bad selection.

On a terminal, the prompt shows the message and asks again. An invalid scripted answer fails the test, and an invalid default fails with [`PromptError::InvalidAnswer`](enum.PromptError.md#variant.InvalidAnswer "variant laravel::console::PromptError::InvalidAnswer").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#133)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MultiselectPrompt](struct.MultiselectPrompt.md)\<'\_, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#134)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#270)

### impl\<'a, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [MultiselectPrompt](struct.MultiselectPrompt.md)\<'a, T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#271)

#### `type Output = Result<Vec<T>, PromptError>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#272)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <MultiselectPrompt<'a, T> as IntoFuture>::Output> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt/menu.rs#274)

#### `fn into_future(self) -> <MultiselectPrompt<'a, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
