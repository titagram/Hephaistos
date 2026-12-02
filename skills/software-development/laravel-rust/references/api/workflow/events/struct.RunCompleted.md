> Laravel Rust 0.1.4 · `laravel::workflow::events::RunCompleted` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/events/struct.RunCompleted.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#24)

[laravel](../../index.md)::[workflow](../index.md)::[events](index.md)

# Struct RunCompleted 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#24)

``` rust
#[non_exhaustive]pub struct RunCompleted {
    pub run_id: RunId,
    pub workflow: String,
}
```

Dispatched when a run’s workflow returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.run_id"></a>

[§](#structfield.run_id)`run_id: `[<code>RunId</code>](../struct.RunId.md)

The run’s ID.

<a id="structfield.workflow"></a>

[§](#structfield.workflow)`workflow: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The workflow’s registered name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RunCompleted"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#22)

### `impl Clone for RunCompleted`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#22)

#### `fn clone(&self) -> RunCompleted`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RunCompleted"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#22)

### `impl Debug for RunCompleted`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/events.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
