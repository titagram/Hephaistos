> Laravel Rust 0.1.4 · `laravel::queue::JobTimedOut` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.JobTimedOut.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#253)

[laravel](../index.md)::[queue](index.md)

# Struct JobTimedOut 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#253)

``` rust
pub struct JobTimedOut { /* private fields */ }
```

The error for a job that ran longer than its `timeout` and was stopped.

The attempt counts as a failure, so the worker retries the job while it has tries left.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#257)

### `impl JobTimedOut`

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#264)

#### `pub fn after(&self) -> ExactDuration`

How long the attempt was allowed to run.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl Clone for JobTimedOut`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

#### `fn clone(&self) -> JobTimedOut`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl Copy for JobTimedOut`

<a id="impl-Debug-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl Debug for JobTimedOut`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#269)

### `impl Display for JobTimedOut`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#270)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl Eq for JobTimedOut`

<a id="impl-Error-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl Error for JobTimedOut`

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

<a id="impl-PartialEq-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl PartialEq for JobTimedOut`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

#### `fn eq(&self, other: &JobTimedOut) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-JobTimedOut"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#252)

### `impl StructuralPartialEq for JobTimedOut`
