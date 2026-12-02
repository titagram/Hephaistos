> Laravel Rust 0.1.4 · `laravel::workflow::store::Created` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/enum.Created.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#109)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Enum Created 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#109)

``` rust
#[non_exhaustive]pub enum Created {
    Saved,
    Existing(RunId),
    Taken {
        token: String,
        owner: RunId,
    },
}
```

What [`Store::create`](trait.Store.md#tymethod.create "method laravel::workflow::store::Store::create") did.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Saved"></a>

### Saved

The store saved the run, which owns its tokens.

<a id="variant.Existing"></a>

### Existing([RunId](../struct.RunId.md))

An unfinished run holds the new run’s [`unique`](struct.NewRun.md#structfield.unique "field laravel::workflow::store::NewRun::unique") key, so the store saved nothing. The ID is that run’s.

<a id="variant.Taken"></a>

### Taken

An unfinished run owns one of the new run’s [`tokens`](struct.NewRun.md#structfield.tokens "field laravel::workflow::store::NewRun::tokens"), so the store saved nothing.

<a id="variant.Taken.fields"></a>

#### Fields

<a id="variant.Taken.field.token"></a>

[§](#variant.Taken.field.token)`token: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The token that the other run owns.

<a id="variant.Taken.field.owner"></a>

[§](#variant.Taken.field.owner)`owner: `[<code>RunId</code>](../struct.RunId.md)

The run that owns the token.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Created"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

### `impl Clone for Created`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

#### `fn clone(&self) -> Created`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Created"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

### `impl Debug for Created`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Created"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

### `impl Eq for Created`

<a id="impl-PartialEq-for-Created"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

### `impl PartialEq for Created`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

#### `fn eq(&self, other: &Created) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Created"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#107)

### `impl StructuralPartialEq for Created`
