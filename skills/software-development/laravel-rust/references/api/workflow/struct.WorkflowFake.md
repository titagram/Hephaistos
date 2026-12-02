> Laravel Rust 0.1.4 · `laravel::workflow::WorkflowFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.WorkflowFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#49)

[laravel](../index.md)::[workflow](index.md)

# Struct WorkflowFake 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#49)

``` rust
pub struct WorkflowFake { /* private fields */ }
```

The starts that a workflow fake recorded, with assertions. [`fake()`](fn.fake.md "fn laravel::workflow::fake") returns it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-WorkflowFake"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#59)

### `impl WorkflowFake`

<a id="method.started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#65)

#### `pub fn started<W>(&self) -> Vec<W>`

where W: [Workflow](trait.Workflow.md),

The runs of `W` that started, in order, decoded from their input.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if a run’s input doesn’t decode as `W`.

<a id="method.assert_started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#87)

#### `pub fn assert_started<W>(&self) -> &WorkflowFake`

where W: [Workflow](trait.Workflow.md),

Assert that a run of `W` started.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if no run of `W` started. The message lists what the fake recorded.

<a id="method.assert_started_times"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#103)

#### `pub fn assert_started_times<W>(&self, expected: usize) -> &WorkflowFake`

where W: [Workflow](trait.Workflow.md),

Assert that exactly this many runs of `W` started.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if a different number started. The message lists what the fake recorded.

<a id="method.assert_started_where"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#120)

#### `pub fn assert_started_where<W>( &self, predicate: impl Fn(&W) -> bool, ) -> &WorkflowFake`

where W: [Workflow](trait.Workflow.md),

Assert that a run of `W` started whose input matches the predicate.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if no run matches. The message lists what the fake recorded.

<a id="method.assert_nothing_started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#136)

#### `pub fn assert_nothing_started(&self) -> &WorkflowFake`

Assert that no run started.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics if a run started. The message lists what the fake recorded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-WorkflowFake"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#53)

### `impl Debug for WorkflowFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/fake.rs#54)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
