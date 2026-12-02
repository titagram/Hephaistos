> Laravel Rust 0.1.4 · `laravel::workflow::RunInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.RunInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#14)

[laravel](../index.md)::[workflow](index.md)

# Struct RunInfo 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#14)

``` rust
pub struct RunInfo { /* private fields */ }
```

A run’s status, steps, and output or error, as [`workflow::find`](fn.find.md "fn laravel::workflow::find") reads them.

`RunInfo` serializes, so a route may return it for a progress page.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#29)

### `impl RunInfo`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#48)

#### `pub const fn id(&self) -> RunId`

The run’s ID.

<a id="method.workflow"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#54)

#### `pub fn workflow(&self) -> &str`

The workflow’s registered name.

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#60)

#### `pub const fn status(&self) -> Status`

How far the run has come.

<a id="method.steps"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#66)

#### `pub fn steps(&self) -> &[StepInfo]`

The run’s steps, sleeps, and waits, in the order the run first reached them.

<a id="method.output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#75)

#### `pub fn output<T>(&self) -> Result<Option<T>, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

What the workflow returned, or `None` if the run hasn’t completed.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the output doesn’t decode as `T`.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#85)

#### `pub fn error(&self) -> Option<&str>`

The error the run failed with, or the reason it was cancelled.

<a id="method.attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#91)

#### `pub const fn attributes(&self) -> &BTreeMap<String, String>`

The run’s labels, set when it started and with [`Run::set_attribute`](struct.Run.md#method.set_attribute "method laravel::workflow::Run::set_attribute").

<a id="method.purged"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#100)

#### `pub const fn purged(&self) -> bool`

Whether the store deleted the run’s data when the run finished.

A run started with [`purge_when_finished`](struct.PendingStart.md#method.purge_when_finished "method laravel::workflow::PendingStart::purge_when_finished") loses its output, its error, and its steps’ outputs and errors when it finishes.

<a id="method.wake_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#107)

#### `pub const fn wake_at(&self) -> Option<Timestamp>`

When the run next has something to do, or `None` if it has ended or is waiting only for a resume.

<a id="method.created_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#113)

#### `pub const fn created_at(&self) -> Timestamp`

When the run started.

<a id="method.finished_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#119)

#### `pub const fn finished_at(&self) -> Option<Timestamp>`

When the run completed, failed, or was cancelled, or `None` if it hasn’t ended.

<a id="method.waiting_for"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#124)

#### `pub fn waiting_for(&self) -> impl Iterator<Item = &str>`

The tokens the run is waiting for, with a wait or an inbox.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl Clone for RunInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

#### `fn clone(&self) -> RunInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl Debug for RunInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl Eq for RunInfo`

<a id="impl-PartialEq-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl PartialEq for RunInfo`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

#### `fn eq(&self, other: &RunInfo) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl Serialize for RunInfo`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-RunInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#13)

### `impl StructuralPartialEq for RunInfo`
