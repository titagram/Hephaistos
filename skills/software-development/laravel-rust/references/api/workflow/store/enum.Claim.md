> Laravel Rust 0.1.4 · `laravel::workflow::store::Claim` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/enum.Claim.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#423)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Enum Claim 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#423)

``` rust
#[non_exhaustive]pub enum Claim {
    Claimed {
        run: Box<RunRecord>,
        entries: Vec<Entry>,
        lease: Lease,
    },
    Held,
    Ended,
}
```

What [`Store::claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") found.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Claimed"></a>

### Claimed

The caller holds the run’s lease. The run’s status is now [`Status::Running`](../enum.Status.md#variant.Running "variant laravel::workflow::Status::Running").

<a id="variant.Claimed.fields"></a>

#### Fields

<a id="variant.Claimed.field.run"></a>

[§](#variant.Claimed.field.run)`run: `[<code>Box</code>](https://doc.rust-lang.org/nightly/alloc/boxed/struct.Box.html)`<`[<code>RunRecord</code>](struct.RunRecord.md)`>`

The claimed run record.

<a id="variant.Claimed.field.entries"></a>

[§](#variant.Claimed.field.entries)`entries: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Entry</code>](struct.Entry.md)`>`

The run’s journal entries, in the order the run first reached them.

<a id="variant.Claimed.field.lease"></a>

[§](#variant.Claimed.field.lease)`lease: `[<code>Lease</code>](struct.Lease.md)

The fencing token identifying this lease.

<a id="variant.Held"></a>

### Held

Another caller holds the run’s lease.

<a id="variant.Ended"></a>

### Ended

The run doesn’t exist or has completed, failed, or been cancelled.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

### `impl Clone for Claim`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

#### `fn clone(&self) -> Claim`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

### `impl Debug for Claim`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

### `impl Eq for Claim`

<a id="impl-PartialEq-for-Claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

### `impl PartialEq for Claim`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

#### `fn eq(&self, other: &Claim) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#421)

### `impl StructuralPartialEq for Claim`
