> Laravel Rust 0.1.4 · `laravel::workflow::PendingCancel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.PendingCancel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#381)

[laravel](../index.md)::[workflow](index.md)

# Struct PendingCancel 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#381)

``` rust
pub struct PendingCancel { /* private fields */ }
```

A cancel that [`cancel`](fn.cancel.md "fn laravel::workflow::cancel") builds. Await it to cancel the run.

<a id="errors"></a>

## [§](#errors)Errors

Awaiting the cancel returns an error if the store fails.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingCancel"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#387)

### `impl PendingCancel`

<a id="method.reason"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#389)

#### `pub fn reason(self, reason: impl Into<String>) -> PendingCancel`

Set why the run is cancelled, which [`RunInfo::error`](struct.RunInfo.md#method.error "method laravel::workflow::RunInfo::error") and `workflow:show` show.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-PendingCancel"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#379)

### `impl Debug for PendingCancel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#379)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingCancel"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#395)

### `impl IntoFuture for PendingCancel`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#396)

#### `type Output = Result<bool, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#397)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<bool, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#399)

#### `fn into_future(self) -> <PendingCancel as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
