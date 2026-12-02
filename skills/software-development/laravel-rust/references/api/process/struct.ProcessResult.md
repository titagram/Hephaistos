> Laravel Rust 0.1.4 · `laravel::process::ProcessResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.ProcessResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#23)

[laravel](../index.md)::[process](index.md)

# Struct ProcessResult 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#23)

``` rust
pub struct ProcessResult { /* private fields */ }
```

What a finished process wrote, and how it exited.

``` rust
let result = laravel::process::run(["ls", "-la"]).await?;

if result.successful() && result.see_in_output("Cargo.toml") {
    // ...
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#30)

### `impl ProcessResult`

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#32)

#### `pub fn command(&self) -> &str`

The command line that ran.

<a id="method.successful"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#37)

#### `pub fn successful(&self) -> bool`

Whether the process exited with code `0`.

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#42)

#### `pub fn failed(&self) -> bool`

Whether the process exited with a nonzero code or was killed.

<a id="method.exit_code"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#47)

#### `pub fn exit_code(&self) -> Option<i32>`

The exit code, or `None` if a signal killed the process or the process timed out.

<a id="method.output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#54)

#### `pub fn output(&self) -> Cow<'_, str>`

Standard output as text, with invalid UTF-8 replaced.

The text is empty for a [quiet](struct.Process.md#method.quietly "method laravel::process::Process::quietly") process.

<a id="method.output_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#59)

#### `pub fn output_bytes(&self) -> &[u8] ⓘ`

Standard output, as bytes.

<a id="method.error_output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#66)

#### `pub fn error_output(&self) -> Cow<'_, str>`

Standard error as text, with invalid UTF-8 replaced.

The text is empty for a [quiet](struct.Process.md#method.quietly "method laravel::process::Process::quietly") process.

<a id="method.error_output_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#71)

#### `pub fn error_output_bytes(&self) -> &[u8] ⓘ`

Standard error, as bytes.

<a id="method.see_in_output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#76)

#### `pub fn see_in_output(&self, text: &str) -> bool`

Whether standard output contains `text`.

<a id="method.see_in_error_output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#81)

#### `pub fn see_in_error_output(&self, text: &str) -> bool`

Whether standard error contains `text`.

<a id="method.ensure_successful"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#98)

#### `pub fn ensure_successful(self) -> Result<ProcessResult, ProcessFailed>`

Return the result if the process succeeded, or a [`ProcessFailed`](struct.ProcessFailed.md "struct laravel::process::ProcessFailed") error if it didn’t.

``` rust
let result = laravel::process::run(["git", "pull"]).await?.ensure_successful()?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns [`ProcessFailed`](struct.ProcessFailed.md "struct laravel::process::ProcessFailed") if the process exited with a nonzero code or was killed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

### `impl Clone for ProcessResult`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

#### `fn clone(&self) -> ProcessResult`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

### `impl Debug for ProcessResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

### `impl Eq for ProcessResult`

<a id="impl-PartialEq-for-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

### `impl PartialEq for ProcessResult`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

#### `fn eq(&self, other: &ProcessResult) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ProcessResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#22)

### `impl StructuralPartialEq for ProcessResult`
