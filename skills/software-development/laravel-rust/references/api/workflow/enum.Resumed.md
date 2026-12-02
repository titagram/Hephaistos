> Laravel Rust 0.1.4 · `laravel::workflow::Resumed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/enum.Resumed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#260)

[laravel](../index.md)::[workflow](index.md)

# Enum Resumed 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#260)

``` rust
#[non_exhaustive]pub enum Resumed {
    Delivered,
    NotFound,
    Pending,
}
```

What [`resume`](fn.resume.md "fn laravel::workflow::resume") did with its value.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Delivered"></a>

### Delivered

The run that owns the token keeps the value, and the run’s next advance is queued if it was waiting for it.

<a id="variant.NotFound"></a>

### NotFound

No unfinished run owns the token, so the value went nowhere.

<a id="variant.Pending"></a>

### Pending

The resume waits for the current database transaction to commit.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl Clone for Resumed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

#### `fn clone(&self) -> Resumed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl Copy for Resumed`

<a id="impl-Debug-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl Debug for Resumed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl Eq for Resumed`

<a id="impl-PartialEq-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl PartialEq for Resumed`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

#### `fn eq(&self, other: &Resumed) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Resumed"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#258)

### `impl StructuralPartialEq for Resumed`
