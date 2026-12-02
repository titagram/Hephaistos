> Laravel Rust 0.1.4 · `laravel::testing::TestRun` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestRun.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#181)

[laravel](../index.md)::[testing](index.md)

# Struct TestRun 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#181)

``` rust
pub struct TestRun { /* private fields */ }
```

A run that a test started with [`RunsWorkflows::workflow`](trait.RunsWorkflows.md#tymethod.workflow "method laravel::testing::RunsWorkflows::workflow").

The run advances only when the test calls [`advance`](#method.advance "method laravel::testing::TestRun::advance") or [`resume`](#method.resume "method laravel::testing::TestRun::resume"). Its assertions check the run as it was after the most recent of those calls.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestRun"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#218)

### `impl TestRun`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#221)

#### `pub const fn id(&self) -> RunId`

The run’s ID.

<a id="method.info"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#227)

#### `pub fn info(&self) -> Option<RunInfo>`

The run as it was after the most recent advance, or `None` once its store no longer has it.

<a id="method.advance"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#241)

#### `pub async fn advance(&self) -> &Self`

Advance the run once at the application’s current time, as a worker does when the run wakes up.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the store fails.

<a id="method.resume"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#267)

#### `pub async fn resume<T: Serialize>( &self, token: impl Into<Token<T>>, value: T, ) -> &Self`

Give `value` to the run’s wait for `token`, as [`workflow::resume`](../workflow/fn.resume.md "fn laravel::workflow::resume") does, and then advance the run.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the value doesn’t serialize, when this run doesn’t own the token, or when the store fails.

<a id="method.assert_completed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#323)

#### `pub fn assert_completed(&self) -> &Self`

Assert that the run completed.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the run didn’t complete. The message shows the run.

<a id="method.assert_completed_with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#335)

#### `pub fn assert_completed_with(&self, expected: impl Serialize) -> &Self`

Assert that the run completed, and that its workflow returned `expected`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the run didn’t complete, with a message that shows the run, or when the workflow returned another value.

<a id="method.assert_failed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#349)

#### `pub fn assert_failed(&self) -> &Self`

Assert that the run failed and won’t be tried again.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the run didn’t fail. The message shows the run.

<a id="method.assert_failed_with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#361)

#### `pub fn assert_failed_with(&self, message: &str) -> &Self`

Assert that the run failed and won’t be tried again, with an error that contains `message`.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the run didn’t fail, with a message that shows the run, or when it failed with another error.

<a id="method.assert_sleeping"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#377)

#### `pub fn assert_sleeping(&self) -> &Self`

Assert that the run is sleeping.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the run isn’t sleeping. The message shows the run.

<a id="method.assert_waiting_for"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#395)

#### `pub fn assert_waiting_for(&self, token: impl AsRef<str>) -> &Self`

Assert that the run is waiting for `token`.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the run isn’t waiting for `token`. The message shows the run.

<a id="method.assert_retrying"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#410)

#### `pub fn assert_retrying(&self, name: &str) -> &Self`

Assert that the step `name` failed a try and is waiting for its backoff before it tries again.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when the step isn’t waiting to retry. The message shows the run.

<a id="method.assert_step_ran"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#425)

#### `pub fn assert_step_ran(&self, name: &str) -> &Self`

Assert that the step `name` completed.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when the step didn’t complete. The message shows the run.

<a id="method.assert_step_not_ran"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#439)

#### `pub fn assert_step_not_ran(&self, name: &str) -> &Self`

Assert that the step `name` hasn’t run.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when the step was tried. The message shows the run.

<a id="method.assert_step_tries"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#450)

#### `pub fn assert_step_tries(&self, name: &str, count: u32) -> &Self`

Assert that the step `name` was tried this many times.

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics when the step was tried another number of times. The message shows the run.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestRun"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#189)

### `impl Debug for TestRun`

Formats the run as `workflow:show` lists it, with one line per step, for assertion messages.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#190)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
