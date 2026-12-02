> Laravel Rust 0.1.4 · `laravel::workflow::Started` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/enum.Started.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#60)

[laravel](../index.md)::[workflow](index.md)

# Enum Started 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#60)

``` rust
#[non_exhaustive]pub enum Started {
    New(RunId),
    Existing(RunId),
    Pending(RunId),
}
```

What a [unique](struct.PendingStart.md#method.unique "method laravel::workflow::PendingStart::unique") start did.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.New"></a>

### New([RunId](struct.RunId.md))

The start saved a new run and queued its first advance.

<a id="variant.Existing"></a>

### Existing([RunId](struct.RunId.md))

An unfinished run already held the key, so the start saved nothing. The ID is the existing run’s.

<a id="variant.Pending"></a>

### Pending([RunId](struct.RunId.md))

The start waits for the current database transaction to commit. The run starts then, unless an unfinished run holds the key by that time.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#71)

### `impl Started`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#75)

#### `pub const fn id(self) -> RunId`

The ID of the new run, of the run that holds the key, or of the run that starts when the transaction commits.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl Clone for Started`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

#### `fn clone(&self) -> Started`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl Copy for Started`

<a id="impl-Debug-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl Debug for Started`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl Eq for Started`

<a id="impl-PartialEq-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl PartialEq for Started`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

#### `fn eq(&self, other: &Started) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Started"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#58)

### `impl StructuralPartialEq for Started`
