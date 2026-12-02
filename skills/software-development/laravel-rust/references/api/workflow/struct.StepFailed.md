> Laravel Rust 0.1.4 · `laravel::workflow::StepFailed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.StepFailed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1216)

[laravel](../index.md)::[workflow](index.md)

# Struct StepFailed 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1216)

``` rust
pub struct StepFailed { /* private fields */ }
```

The error when a step fails for good, because it ran out of tries or returned [`fatal`](fn.fatal.md "fn laravel::workflow::fatal").

`run.step(..).await` returns this error on the advance where the step fails and on every later advance, so code that branches on it takes the same branch in each replay.

``` rust
if let Err(error) = run.step("book hotel", book_hotel()).await
    && let Some(failed) = error.downcast_ref::<StepFailed>()
{
    tracing::warn!(step = failed.step(), error = failed.error(), "the hotel couldn't be booked");
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1221)

### `impl StepFailed`

<a id="method.step"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1231)

#### `pub fn step(&self) -> &str`

The step’s name.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1237)

#### `pub fn error(&self) -> &str`

The error message from the step’s last try.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl Clone for StepFailed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

#### `fn clone(&self) -> StepFailed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl Debug for StepFailed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl Display for StepFailed`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl Eq for StepFailed`

<a id="impl-Error-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl Error for StepFailed`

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

<a id="impl-PartialEq-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl PartialEq for StepFailed`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

#### `fn eq(&self, other: &StepFailed) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-StepFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1214)

### `impl StructuralPartialEq for StepFailed`
