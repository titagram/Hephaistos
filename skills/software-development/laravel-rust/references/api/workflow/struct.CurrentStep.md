> Laravel Rust 0.1.4 · `laravel::workflow::CurrentStep` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.CurrentStep.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#718)

[laravel](../index.md)::[workflow](index.md)

# Struct CurrentStep 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#718)

``` rust
pub struct CurrentStep { /* private fields */ }
```

The step whose work is running, as [`current_step`](fn.current_step.md "fn laravel::workflow::current_step") returns it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#724)

### `impl CurrentStep`

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#730)

#### `pub fn key(&self) -> &str`

A key that is the same on every try of the step and differs between steps and runs.

The key is the run’s ID and the step’s name, as in `0193b1a2-…:charge card`. Pass it as an API’s idempotency key, so a try that runs again after a crash doesn’t repeat the call.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#736)

#### `pub fn name(&self) -> &str`

The step’s name.

<a id="method.attempt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#742)

#### `pub const fn attempt(&self) -> u32`

The number of this try, counting from 1.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

### `impl Clone for CurrentStep`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

#### `fn clone(&self) -> CurrentStep`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

### `impl Debug for CurrentStep`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

### `impl Eq for CurrentStep`

<a id="impl-PartialEq-for-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

### `impl PartialEq for CurrentStep`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

#### `fn eq(&self, other: &CurrentStep) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-CurrentStep"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#717)

### `impl StructuralPartialEq for CurrentStep`
