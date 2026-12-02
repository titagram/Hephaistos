> Laravel Rust 0.1.4 · `laravel::workflow::StepInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.StepInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#149)

[laravel](../index.md)::[workflow](index.md)

# Struct StepInfo 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#149)

``` rust
pub struct StepInfo { /* private fields */ }
```

One step, sleep, or wait of a [`RunInfo`](struct.RunInfo.md "struct laravel::workflow::RunInfo").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#161)

### `impl StepInfo`

<a id="method.kind"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#180)

#### `pub const fn kind(&self) -> Kind`

Whether the entry is a step, a sleep, or a wait.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#186)

#### `pub fn name(&self) -> &str`

The step’s or sleep’s name, or the wait’s token.

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#192)

#### `pub const fn status(&self) -> EntryStatus`

How far the entry has come.

<a id="method.tries"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#198)

#### `pub const fn tries(&self) -> u32`

How many times the step has been tried.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#204)

#### `pub fn error(&self) -> Option<&str>`

The error from the step’s last failed try, if any.

<a id="method.wake_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#210)

#### `pub const fn wake_at(&self) -> Option<Timestamp>`

When the sleep ends, the wait times out, or the step is tried again, if any of those is due.

<a id="method.started_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#216)

#### `pub const fn started_at(&self) -> Timestamp`

When the run first reached the entry.

<a id="method.finished_at"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#222)

#### `pub const fn finished_at(&self) -> Option<Timestamp>`

When the entry completed or failed, or `None` if it hasn’t finished.

<a id="method.timed_out"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#228)

#### `pub const fn timed_out(&self) -> bool`

Whether the entry is a wait that timed out before a resume gave it a value.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl Clone for StepInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

#### `fn clone(&self) -> StepInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl Debug for StepInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl Eq for StepInfo`

<a id="impl-PartialEq-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl PartialEq for StepInfo`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

#### `fn eq(&self, other: &StepInfo) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl Serialize for StepInfo`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-StepInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/info.rs#148)

### `impl StructuralPartialEq for StepInfo`
