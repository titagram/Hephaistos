> Laravel Rust 0.1.4 · `laravel::queue::events::JobFailed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/events/struct.JobFailed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#59)

[laravel](../../index.md)::[queue](../index.md)::[events](index.md)

# Struct JobFailed 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#59)

``` rust
#[non_exhaustive]pub struct JobFailed {
    pub job: JobInfo,
    pub error: Error,
}
```

The event dispatched when a job fails for good, after the job’s `failed` hook runs.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.job"></a>

[§](#structfield.job)`job: `[<code>JobInfo</code>](struct.JobInfo.md)

The job that failed.

<a id="structfield.error"></a>

[§](#structfield.error)`error: `[<code>Error</code>](../../struct.Error.md)

The error the job failed with.

Check what failed with [`Error::is`](../../struct.Error.md#method.is "method laravel::Error::is"), such as `error.is::<JobTimedOut>()` for [`JobTimedOut`](../struct.JobTimedOut.md "struct laravel::queue::JobTimedOut").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#57)

### `impl Clone for JobFailed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#57)

#### `fn clone(&self) -> JobFailed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JobFailed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#57)

### `impl Debug for JobFailed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#57)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
