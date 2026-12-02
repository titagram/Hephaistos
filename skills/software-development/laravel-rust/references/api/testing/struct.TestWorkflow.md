> Laravel Rust 0.1.4 · `laravel::testing::TestWorkflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestWorkflow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#72)

[laravel](../index.md)::[testing](index.md)

# Struct TestWorkflow 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#72)

``` rust
pub struct TestWorkflow<W> { /* private fields */ }
```

A run about to start, from [`RunsWorkflows::workflow`](trait.RunsWorkflows.md#tymethod.workflow "method laravel::testing::RunsWorkflows::workflow").

Await it to start the run and advance it until it finishes or suspends. Awaiting it returns a [`TestRun`](struct.TestRun.md "struct laravel::testing::TestRun").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestWorkflow%3CW%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#85)

### impl\<W: [Workflow](../workflow/trait.Workflow.md)\> [TestWorkflow](struct.TestWorkflow.md)\<W\>

<a id="method.with_step"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#94)

#### `pub fn with_step(self, name: impl Into<String>, output: impl Serialize) -> Self`

Record `output` as the result of the step `name`, so the step’s work doesn’t run.

The test then doesn’t need to fake the service that the step calls.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `output` doesn’t serialize.

<a id="method.claim"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#104)

#### `pub fn claim(self, token: impl AsRef<str>) -> Self`

Make the run own `token` from its start, as [`PendingStart::claim`](../workflow/struct.PendingStart.md#method.claim "method laravel::workflow::PendingStart::claim") does, so the test can resume the token before the run reaches its wait.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestWorkflow%3CW%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#79)

### impl\<W\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [TestWorkflow](struct.TestWorkflow.md)\<W\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#80)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-TestWorkflow%3CW%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#161)

### impl\<W: [Workflow](../workflow/trait.Workflow.md)\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [TestWorkflow](struct.TestWorkflow.md)\<W\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#162)

#### `type Output = TestRun`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#163)

#### `type IntoFuture = Pin<Box<dyn Future<Output = TestRun> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#165)

#### `fn into_future(self) -> Self::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
