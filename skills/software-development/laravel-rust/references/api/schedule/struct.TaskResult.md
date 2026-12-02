> Laravel Rust 0.1.4 · `laravel::schedule::TaskResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/struct.TaskResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#328)

[laravel](../index.md)::[schedule](index.md)

# Struct TaskResult 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#328)

``` rust
#[non_exhaustive]pub struct TaskResult {
    pub task: TaskInfo,
    pub exit_code: Option<i32>,
    pub error: Option<Error>,
    pub duration: ExactDuration,
    pub output: Option<TaskOutput>,
}
```

How a scheduled task ended, for its `after`, `on_success`, and `on_failure` hooks.

A hook takes `Event<TaskResult>`, then any `Inject<T>` services and `Section<T>` config sections.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.task"></a>

[§](#structfield.task)`task: `[<code>TaskInfo</code>](struct.TaskInfo.md)

The task that ran.

<a id="structfield.exit_code"></a>

[§](#structfield.exit_code)`exit_code: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>i32</code>](https://doc.rust-lang.org/nightly/std/primitive.i32.html)`>`

The process’s exit code, or `0` for a callback that succeeded.

The code is `None` when a signal killed the process or when a callback failed.

<a id="structfield.error"></a>

[§](#structfield.error)`error: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Error</code>](../struct.Error.md)`>`

The error from running the task, or from its hooks in a finished event.

Check what failed with [`Error::is`](../struct.Error.md#method.is "method laravel::Error::is").

<a id="structfield.duration"></a>

[§](#structfield.duration)`duration: `[<code>ExactDuration</code>](../time/struct.ExactDuration.md)

How long the `before` hooks and the task took, not counting the hooks that run after.

<a id="structfield.output"></a>

[§](#structfield.output)`output: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>TaskOutput</code>](struct.TaskOutput.md)`>`

The task’s output file, if the task sets one with [`Task::send_output_to`](struct.Task.md#method.send_output_to "method laravel::schedule::Task::send_output_to") or [`Task::append_output_to`](struct.Task.md#method.append_output_to "method laravel::schedule::Task::append_output_to").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TaskResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#421)

### `impl TaskResult`

<a id="method.succeeded"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#427)

#### `pub fn succeeded(&self) -> bool`

Whether the task ran without an error and exited with code `0`.

In a hook, the result describes only the task. In a finished event, a hook that failed also makes the result unsuccessful.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TaskResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#326)

### `impl Clone for TaskResult`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#326)

#### `fn clone(&self) -> TaskResult`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TaskResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#326)

### `impl Debug for TaskResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#326)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
