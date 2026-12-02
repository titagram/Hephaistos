> Laravel Rust 0.1.4 · `laravel::schedule::events::ScheduledTaskStarting` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/events/struct.ScheduledTaskStarting.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#29)

[laravel](../../index.md)::[schedule](../index.md)::[events](index.md)

# Struct ScheduledTaskStarting 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#29)

``` rust
#[non_exhaustive]pub struct ScheduledTaskStarting {
    pub task: TaskInfo,
}
```

Dispatched before a task’s `before` callbacks and the task itself run.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.task"></a>

[§](#structfield.task)`task: `[<code>TaskInfo</code>](../struct.TaskInfo.md)

The task about to run.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ScheduledTaskStarting"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#27)

### `impl Clone for ScheduledTaskStarting`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#27)

#### `fn clone(&self) -> ScheduledTaskStarting`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ScheduledTaskStarting"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#27)

### `impl Debug for ScheduledTaskStarting`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#27)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
