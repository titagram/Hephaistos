> Laravel Rust 0.1.4 · `laravel::schedule::TaskInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/struct.TaskInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#310)

[laravel](../index.md)::[schedule](index.md)

# Struct TaskInfo 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#310)

``` rust
#[non_exhaustive]pub struct TaskInfo {
    pub name: String,
    pub command: Option<String>,
    pub arguments: Vec<String>,
    pub expression: String,
}
```

What a scheduled task runs, as [`events`](events/index.md "mod laravel::schedule::events") and [`TaskResult`](struct.TaskResult.md "struct laravel::schedule::TaskResult") report it.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name given with [`Task::name`](struct.Task.md#method.name "method laravel::schedule::Task::name"), or else the callback’s path or the command line.

<a id="structfield.command"></a>

[§](#structfield.command)`command: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The application command’s name, the program, or the shell script, or `None` for a callback.

<a id="structfield.arguments"></a>

[§](#structfield.arguments)`arguments: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The arguments after the command or program, with invalid UTF-8 replaced.

<a id="structfield.expression"></a>

[§](#structfield.expression)`expression: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The five-field cron expression.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TaskInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

### `impl Clone for TaskInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

#### `fn clone(&self) -> TaskInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TaskInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

### `impl Debug for TaskInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Serialize-for-TaskInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

### `impl Serialize for TaskInfo`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#308)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
