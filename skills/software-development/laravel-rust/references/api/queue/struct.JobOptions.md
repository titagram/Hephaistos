> Laravel Rust 0.1.4 · `laravel::queue::JobOptions` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.JobOptions.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#93)

[laravel](../index.md)::[queue](index.md)

# Struct JobOptions 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#93)

``` rust
#[non_exhaustive]pub struct JobOptions {
    pub queue: Option<&'static str>,
    pub tries: Option<u32>,
    pub max_errors: Option<u32>,
    pub backoff: Vec<ExactDuration>,
    pub timeout: Option<ExactDuration>,
    pub retry_for: Option<ExactDuration>,
    pub debounce_for: Option<ExactDuration>,
    pub max_wait: Option<ExactDuration>,
    pub fail_when_missing_models: bool,
}
```

A job’s queue, retries, and timeout, from the options of [`#[job(..)]`](attr.job.md "attr laravel::queue::job").

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<&'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)`>`

The queue the job joins when its dispatch doesn’t name another.

<a id="structfield.tries"></a>

[§](#structfield.tries)`tries: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)`>`

How many times the job may run, counting releases, or `None` for the worker’s default. The worker ignores this limit when `retry_for` is set.

<a id="structfield.max_errors"></a>

[§](#structfield.max_errors)`max_errors: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)`>`

How many of the job’s runs may fail before it fails for good, or `None` for no limit other than `tries`.

A run that stops its worker counts as a failed run. The worker counts errors in the default cache store for a day. When the worker can’t reach the cache, it doesn’t count the error.

<a id="structfield.backoff"></a>

[§](#structfield.backoff)`backoff: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>ExactDuration</code>](../time/struct.ExactDuration.md)`>`

How long to wait before each retry, in order. The last delay repeats once the list runs out.

<a id="structfield.timeout"></a>

[§](#structfield.timeout)`timeout: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../time/struct.ExactDuration.md)`>`

How long one attempt may run, or `None` for the worker’s default.

<a id="structfield.retry_for"></a>

[§](#structfield.retry_for)`retry_for: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../time/struct.ExactDuration.md)`>`

How long after dispatch the job may still be retried, or `None` for no limit.

<a id="structfield.debounce_for"></a>

[§](#structfield.debounce_for)`debounce_for: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../time/struct.ExactDuration.md)`>`

How long each dispatch waits before it may run, or `None` to not debounce the job.

Of the waiting dispatches with the same [debounce ID](trait.Job.md#method.debounce_id "method laravel::queue::Job::debounce_id"), only the latest runs.

<a id="structfield.max_wait"></a>

[§](#structfield.max_wait)`max_wait: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../time/struct.ExactDuration.md)`>`

How long the first of a debounced job’s waiting dispatches may wait before a dispatch runs without waiting, or `None` for no limit. The queue ignores this limit without `debounce_for`.

<a id="structfield.fail_when_missing_models"></a>

[§](#structfield.fail_when_missing_models)`fail_when_missing_models: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether to fail the job for good, rather than delete it, when the row of one of its models is gone.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#125)

### `impl JobOptions`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#128)

#### `pub fn new() -> JobOptions`

Create options with nothing set, so the worker’s defaults apply.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#134)

#### `pub const fn queue(self, queue: &'static str) -> JobOptions`

Join this queue when the dispatch doesn’t name another.

<a id="method.tries"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#141)

#### `pub fn tries(self, tries: u32) -> JobOptions`

Run the job at most this many times, counting releases. The value must be at least one.

<a id="method.max_errors"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#148)

#### `pub fn max_errors(self, errors: u32) -> JobOptions`

Fail the job for good once this many runs have failed. The value must be at least one.

<a id="method.backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#155)

#### `pub fn backoff( self, delays: impl IntoIterator<Item = impl Into<ZonedDateTimeArithmetic>>, ) -> JobOptions`

Wait this long before each retry, in order.

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#165)

#### `pub fn timeout(self, timeout: impl Into<ZonedDateTimeArithmetic>) -> JobOptions`

Stop an attempt that runs longer than this.

<a id="method.retry_for"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#172)

#### `pub fn retry_for( self, lifetime: impl Into<ZonedDateTimeArithmetic>, ) -> JobOptions`

Keep retrying the job for at most this long after dispatch, however many runs that takes.

<a id="method.debounce_for"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#179)

#### `pub fn debounce_for( self, delay: impl Into<ZonedDateTimeArithmetic>, ) -> JobOptions`

Hold each dispatch this long, and run only the latest dispatch with the same debounce ID.

<a id="method.max_wait"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#186)

#### `pub fn max_wait(self, wait: impl Into<ZonedDateTimeArithmetic>) -> JobOptions`

Run a dispatch immediately once the first waiting dispatch has waited this long.

<a id="method.fail_when_missing_models"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#197)

#### `pub const fn fail_when_missing_models(self) -> JobOptions`

Fail the job for good with a [`MissingModels`](struct.MissingModels.md "struct laravel::queue::MissingModels") error, rather than delete it, when the row of one of its models is gone.

Without this option, the worker deletes the job without running it, the jobs after it in a chain don’t run, and a batch counts them as skipped.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl Clone for JobOptions`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

#### `fn clone(&self) -> JobOptions`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl Debug for JobOptions`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl Default for JobOptions`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

#### `fn default() -> JobOptions`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl Eq for JobOptions`

<a id="impl-PartialEq-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl PartialEq for JobOptions`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

#### `fn eq(&self, other: &JobOptions) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-JobOptions"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#91)

### `impl StructuralPartialEq for JobOptions`
