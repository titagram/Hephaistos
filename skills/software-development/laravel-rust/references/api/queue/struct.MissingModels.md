> Laravel Rust 0.1.4 · `laravel::queue::MissingModels` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.MissingModels.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#191)

[laravel](../index.md)::[queue](index.md)

# Struct MissingModels 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#191)

``` rust
pub struct MissingModels { /* private fields */ }
```

The error for a queued job, listener, or callback that can’t run because the rows of some of its models are gone.

The worker deletes the job, or skips the callback, without running it. With the `fail_when_missing_models` option, the job fails for good with this error instead, without a retry and without running its `failed` hook, and a callback reports it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#196)

### `impl MissingModels`

<a id="method.model"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#199)

#### `pub const fn model(&self) -> &'static str`

The missing model’s name, such as `User`.

<a id="method.keys"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#205)

#### `pub fn keys(&self) -> &[String]`

The keys that matched no row.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl Clone for MissingModels`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

#### `fn clone(&self) -> MissingModels`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl Debug for MissingModels`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#210)

### `impl Display for MissingModels`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#211)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl Eq for MissingModels`

<a id="impl-Error-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl Error for MissingModels`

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

<a id="impl-PartialEq-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl PartialEq for MissingModels`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

#### `fn eq(&self, other: &MissingModels) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-MissingModels"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#190)

### `impl StructuralPartialEq for MissingModels`
