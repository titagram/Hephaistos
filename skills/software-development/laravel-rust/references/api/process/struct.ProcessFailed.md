> Laravel Rust 0.1.4 · `laravel::process::ProcessFailed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.ProcessFailed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#113)

[laravel](../index.md)::[process](index.md)

# Struct ProcessFailed 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#113)

``` rust
pub struct ProcessFailed { /* private fields */ }
```

The error from [`ProcessResult::ensure_successful`](struct.ProcessResult.md#method.ensure_successful "method laravel::process::ProcessResult::ensure_successful") when a process exited with a nonzero code or was killed by a signal.

The error’s message names the command and the exit code or signal, followed by the last 2,000 bytes of standard output and of standard error.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#117)

### `impl ProcessFailed`

<a id="method.result"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#119)

#### `pub fn result(&self) -> &ProcessResult`

The failed process’s result.

<a id="method.into_result"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#124)

#### `pub fn into_result(self) -> ProcessResult`

The failed process’s result, owned.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

### `impl Clone for ProcessFailed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

#### `fn clone(&self) -> ProcessFailed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#140)

### `impl Debug for ProcessFailed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#141)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#129)

### `impl Display for ProcessFailed`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#130)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

### `impl Eq for ProcessFailed`

<a id="impl-Error-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#149)

### `impl Error for ProcessFailed`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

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

<a id="impl-PartialEq-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

### `impl PartialEq for ProcessFailed`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

#### `fn eq(&self, other: &ProcessFailed) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ProcessFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#112)

### `impl StructuralPartialEq for ProcessFailed`
