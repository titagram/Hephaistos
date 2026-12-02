> Laravel Rust 0.1.4 · `laravel::queue::ParseIdError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.ParseIdError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#243)

[laravel](../index.md)::[queue](index.md)

# Struct ParseIdError 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#243)

``` rust
pub struct ParseIdError(/* private fields */);
```

The error from parsing text that isn’t a UUID as a [`JobId`](struct.JobId.md "struct laravel::queue::JobId") or [`BatchId`](struct.BatchId.md "struct laravel::queue::BatchId").

``` rust
use laravel::queue::{BatchId, JobId, ParseIdError};

let error: ParseIdError = "not-an-id".parse::<JobId>().unwrap_err();
assert_eq!(error.to_string(), "the ID isn't a UUID");
assert!("not-an-id".parse::<BatchId>().is_err());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl Clone for ParseIdError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

#### `fn clone(&self) -> ParseIdError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl Debug for ParseIdError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl Display for ParseIdError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl Eq for ParseIdError`

<a id="impl-Error-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl Error for ParseIdError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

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

<a id="impl-PartialEq-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl PartialEq for ParseIdError`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

#### `fn eq(&self, other: &ParseIdError) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ParseIdError"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#241)

### `impl StructuralPartialEq for ParseIdError`
