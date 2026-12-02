> Laravel Rust 0.1.4 · `laravel::process::ProcessTimedOut` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.ProcessTimedOut.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#173)

[laravel](../index.md)::[process](index.md)

# Struct ProcessTimedOut 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#173)

``` rust
pub struct ProcessTimedOut { /* private fields */ }
```

The error when Laravel kills a process that ran past its [timeout](struct.Process.md#method.timeout "method laravel::process::Process::timeout") or [idle timeout](struct.Process.md#method.idle_timeout "method laravel::process::Process::idle_timeout").

[`Process::run`](struct.Process.md#method.run "method laravel::process::Process::run") and [`RunningProcess::wait`](struct.RunningProcess.md#method.wait "method laravel::process::RunningProcess::wait") return this error inside a [`laravel::Error`](../struct.Error.md "struct laravel::Error"), so read it with [`downcast_ref`](../struct.Error.md#method.downcast_ref "method laravel::Error::downcast_ref"). The error’s message names the command and the limit, followed by the end of the output, in the same format as [`ProcessFailed`](struct.ProcessFailed.md "struct laravel::process::ProcessFailed").

``` rust
use laravel::process::{Process, ProcessTimedOut};
use laravel::time::ToSpan;

if let Err(error) = Process::new(["bash", "import.sh"]).idle_timeout(30.seconds()).run().await
    && let Some(timed_out) = error.downcast_ref::<ProcessTimedOut>()
{
    eprintln!("{}", timed_out.result().output());
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#179)

### `impl ProcessTimedOut`

<a id="method.result"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#183)

#### `pub fn result(&self) -> &ProcessResult`

The result of the process, with the output it wrote before Laravel killed it.

The result’s exit code is `None`.

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#188)

#### `pub fn timeout(&self) -> ExactDuration`

The timeout the process exceeded.

<a id="method.is_idle"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#193)

#### `pub fn is_idle(&self) -> bool`

Whether the process exceeded the idle timeout by going too long without output.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

### `impl Clone for ProcessTimedOut`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

#### `fn clone(&self) -> ProcessTimedOut`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#220)

### `impl Debug for ProcessTimedOut`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#221)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#198)

### `impl Display for ProcessTimedOut`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#199)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

### `impl Eq for ProcessTimedOut`

<a id="impl-Error-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#230)

### `impl Error for ProcessTimedOut`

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

<a id="impl-PartialEq-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

### `impl PartialEq for ProcessTimedOut`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

#### `fn eq(&self, other: &ProcessTimedOut) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ProcessTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/result.rs#172)

### `impl StructuralPartialEq for ProcessTimedOut`
