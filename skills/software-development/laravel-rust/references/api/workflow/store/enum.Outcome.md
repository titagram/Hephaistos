> Laravel Rust 0.1.4 · `laravel::workflow::store::Outcome` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/enum.Outcome.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#442)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Enum Outcome 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#442)

``` rust
#[non_exhaustive]pub enum Outcome {
    Waiting {
        wake_at: Option<Timestamp>,
    },
    Completed {
        output: String,
    },
    Failed {
        error: String,
    },
}
```

How an advance of a run ended, which [`Store::release`](trait.Store.md#tymethod.release "method laravel::workflow::store::Store::release") saves.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Waiting"></a>

### Waiting

The run sleeps, waits for a token, or waits to try a step again.

<a id="variant.Waiting.fields"></a>

#### Fields

<a id="variant.Waiting.field.wake_at"></a>

[§](#variant.Waiting.field.wake_at)`wake_at: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`>`

When the run next has something to do, or `None` when only a [`resume`](trait.Store.md#tymethod.resume "method laravel::workflow::store::Store::resume") moves it on.

<a id="variant.Completed"></a>

### Completed

The workflow returned.

<a id="variant.Completed.fields"></a>

#### Fields

<a id="variant.Completed.field.output"></a>

[§](#variant.Completed.field.output)`output: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

What the workflow returned, as JSON.

<a id="variant.Failed"></a>

### Failed

The workflow failed.

<a id="variant.Failed.fields"></a>

#### Fields

<a id="variant.Failed.field.error"></a>

[§](#variant.Failed.field.error)`error: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The error the workflow failed with.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Outcome"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

### `impl Clone for Outcome`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

#### `fn clone(&self) -> Outcome`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Outcome"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

### `impl Debug for Outcome`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Outcome"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

### `impl Eq for Outcome`

<a id="impl-PartialEq-for-Outcome"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

### `impl PartialEq for Outcome`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

#### `fn eq(&self, other: &Outcome) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Outcome"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#440)

### `impl StructuralPartialEq for Outcome`
