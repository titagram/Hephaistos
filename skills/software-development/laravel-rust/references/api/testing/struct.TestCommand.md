> Laravel Rust 0.1.4 · `laravel::testing::TestCommand` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestCommand.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#117)

[laravel](../index.md)::[testing](index.md)

# Struct TestCommand 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#117)

``` rust
pub struct TestCommand { /* private fields */ }
```

A command to run, from [`MakesConsoleRequests`](trait.MakesConsoleRequests.md "trait laravel::testing::MakesConsoleRequests").

Its methods script the answers to the command’s prompts and the signals it receives. Awaiting it boots the application if needed, runs the command, and returns a [`TestCommandResult`](struct.TestCommandResult.md "struct laravel::testing::TestCommandResult").

A command that fails exits with a nonzero code and writes its error to stderr, including when the application fails to boot. Awaiting it doesn’t panic in that case, so check the result with [`assert_failed`](struct.TestCommandResult.md#method.assert_failed "method laravel::testing::TestCommandResult::assert_failed").

Without any `expects_` calls, each prompt takes its default answer, and a prompt without a default fails the command because it can’t ask anyone. With `expects_` calls, the command must ask exactly the expected prompts, in order.

<a id="panics"></a>

## [§](#panics)Panics

When the test expects prompts, awaiting the command panics if a prompt fails, such as a prompt other than the next expected one or a prompt that rejects its scripted answer. It also panics if the command didn’t ask every expected prompt, or didn’t trap a signal sent with [`sends_signal`](#method.sends_signal "method laravel::testing::TestCommand::sends_signal"). The panic message includes the exit code and both output streams.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestCommand"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#125)

### `impl TestCommand`

<a id="method.expects_question"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#150)

#### `pub fn expects_question( self, question: impl Into<String>, answer: impl Into<String>, ) -> Self`

Expect the command’s next prompt to be a text question, and answer it.

``` rust
use laravel::testing::MakesConsoleRequests;

app.command("make:user")
    .expects_question("Name?", "Taylor")
    .expects_confirmation("Make them an admin?", false)
    .await
    .assert_successful();
```

<a id="method.expects_confirmation"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#155)

#### `pub fn expects_confirmation( self, question: impl Into<String>, answer: bool, ) -> Self`

Expect the command’s next prompt to be a confirmation, and answer it.

<a id="method.expects_choice"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#181)

#### `pub fn expects_choice<T: Send + 'static>( self, question: impl Into<String>, answer: T, ) -> Self`

Expect the command’s next prompt to be a choice, and answer with one of its values.

A string literal answers a menu of `String` or `&str` values. Any other answer must have the menu’s value type. An answer of another type fails the prompt with a message that names both types.

``` rust
use laravel::testing::MakesConsoleRequests;

#[derive(Clone, PartialEq, Eq)]
enum Environment {
    Production,
    Staging,
}

app.command("deploy")
    .expects_choice("Environment?", Environment::Staging)
    .await
    .assert_successful();
```

<a id="method.expects_multiselect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#201)

#### `pub fn expects_multiselect<I, S>( self, question: impl Into<String>, answers: I, ) -> Self`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Expect the command’s next prompt to be a multiselect, and answer with these values.

Each answer must be one of the menu’s options, and may appear only once. The answers must have the menu’s value type, even when there are none. String literals also answer a menu of `String` values. For borrowed text that isn’t a literal, pass owned `String`s.

``` rust
use laravel::testing::MakesConsoleRequests;

app.command("make:user")
    .expects_multiselect("Roles?", ["editor"])
    .await
    .assert_successful();
```

<a id="method.expects_password"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#215)

#### `pub fn expects_password( self, question: impl Into<String>, answer: impl Into<String>, ) -> Self`

Expect the command’s next prompt to be a password, and answer it.

Failure messages and `Debug` output hide the answer.

<a id="method.sends_signal"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#241)

#### `pub fn sends_signal(self, signal: Signal) -> Self`

Send the command a signal once it traps that signal.

The signal arrives the next time the command’s handler yields. Signals arrive in the order you send them, and only this command receives them. The test sends no real process signal and installs no OS handler.

``` rust
use laravel::console::Signal;
use laravel::testing::MakesConsoleRequests;

app.command("queue:work")
    .sends_signal(Signal::Interrupt)
    .await
    .assert_successful();
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestCommand"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#115)

### `impl Debug for TestCommand`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#115)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-TestCommand"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#247)

### `impl IntoFuture for TestCommand`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#248)

#### `type Output = TestCommandResult`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#249)

#### `type IntoFuture = Pin<Box<dyn Future<Output = TestCommandResult> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#251)

#### `fn into_future(self) -> Self::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
