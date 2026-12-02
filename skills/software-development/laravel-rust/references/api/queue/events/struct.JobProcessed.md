> Laravel Rust 0.1.4 · `laravel::queue::events::JobProcessed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/events/struct.JobProcessed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#47)

[laravel](../../index.md)::[queue](../index.md)::[events](index.md)

# Struct JobProcessed 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#47)

``` rust
#[non_exhaustive]pub struct JobProcessed {
    pub job: JobInfo,
    pub outcome: JobOutcome,
    pub duration: ExactDuration,
}
```

The event dispatched after each attempt of a job, however the attempt ended.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.job"></a>

[§](#structfield.job)`job: `[<code>JobInfo</code>](struct.JobInfo.md)

The job that ran.

<a id="structfield.outcome"></a>

[§](#structfield.outcome)`outcome: `[<code>JobOutcome</code>](enum.JobOutcome.md)

How the attempt ended.

<a id="structfield.duration"></a>

[§](#structfield.duration)`duration: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long the attempt took, including its `failed` hook.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobProcessed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#45)

### `impl Clone for JobProcessed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#45)

#### `fn clone(&self) -> JobProcessed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JobProcessed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#45)

### `impl Debug for JobProcessed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#45)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
