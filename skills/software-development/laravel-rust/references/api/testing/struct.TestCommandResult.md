> Laravel Rust 0.1.4 · `laravel::testing::TestCommandResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestCommandResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#292)

[laravel](../index.md)::[testing](index.md)

# Struct TestCommandResult 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#292)

``` rust
pub struct TestCommandResult { /* private fields */ }
```

How a command ended, with assertions.

The result holds the command’s exit code, and its stdout and stderr, which the test captures separately and without terminal styling. When an assertion fails, its message includes the exit code and both output streams.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestCommandResult"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#299)

### `impl TestCommandResult`

<a id="method.exit_code"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#302)

#### `pub const fn exit_code(&self) -> u8`

The command’s exit code.

<a id="method.output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#308)

#### `pub fn output(&self) -> &str`

The command’s stdout, without terminal styling.

<a id="method.error_output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#314)

#### `pub fn error_output(&self) -> &str`

The command’s stderr, without terminal styling.

<a id="method.questions"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#323)

#### `pub fn questions(&self) -> &[String]`

The questions of the prompts the command asked, in order.

The list includes prompts that took their default answer, and prompts that failed the command because they had no default and the test scripted no answers.

<a id="method.assert_exit_code"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#333)

#### `pub fn assert_exit_code(&self, expected: u8) -> &Self`

Assert the exit code.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the command exited with another code.

<a id="method.assert_successful"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#348)

#### `pub fn assert_successful(&self) -> &Self`

Assert that the command succeeded with exit code `0`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the command exited with another code.

<a id="method.assert_failed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#358)

#### `pub fn assert_failed(&self) -> &Self`

Assert that the command failed with a nonzero exit code.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the command exited with `0`.

<a id="method.assert_output_contains"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#373)

#### `pub fn assert_output_contains(&self, expected: &str) -> &Self`

Assert that stdout contains the given text.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when stdout doesn’t contain the text.

<a id="method.assert_error_output_contains"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#388)

#### `pub fn assert_error_output_contains(&self, expected: &str) -> &Self`

Assert that stderr contains the given text.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when stderr doesn’t contain the text.

<a id="method.assert_output_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#403)

#### `pub fn assert_output_missing(&self, unexpected: &str) -> &Self`

Assert that stdout doesn’t contain the given text.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when stdout contains the text.

<a id="method.assert_error_output_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#418)

#### `pub fn assert_error_output_missing(&self, unexpected: &str) -> &Self`

Assert that stderr doesn’t contain the given text.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when stderr contains the text.

<a id="method.assert_no_output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#433)

#### `pub fn assert_no_output(&self) -> &Self`

Assert that the command printed nothing to stdout or stderr.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the command printed something.

<a id="method.assert_asked"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#448)

#### `pub fn assert_asked(&self, question: &str) -> &Self`

Assert that the command asked a prompt with this exact question.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when the command didn’t ask the question.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestCommandResult"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#291)

### `impl Debug for TestCommandResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#291)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
