> Laravel Rust 0.1.4 · `laravel::schedule::events::ScheduledTaskFinished` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/events/struct.ScheduledTaskFinished.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#37)

[laravel](../../index.md)::[schedule](../index.md)::[events](index.md)

# Struct ScheduledTaskFinished 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#37)

``` rust
#[non_exhaustive]pub struct ScheduledTaskFinished {
    pub result: TaskResult,
}
```

Dispatched after a task and its hooks finish, whether the task succeeded or failed.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.result"></a>

[§](#structfield.result)`result: `[<code>TaskResult</code>](../struct.TaskResult.md)

How the task ended, including its hooks’ errors.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ScheduledTaskFinished"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#35)

### `impl Clone for ScheduledTaskFinished`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#35)

#### `fn clone(&self) -> ScheduledTaskFinished`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ScheduledTaskFinished"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#35)

### `impl Debug for ScheduledTaskFinished`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/events.rs#35)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
