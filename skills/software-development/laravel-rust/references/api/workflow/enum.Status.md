> Laravel Rust 0.1.4 · `laravel::workflow::Status` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/enum.Status.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#121)

[laravel](../index.md)::[workflow](index.md)

# Enum Status 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#121)

``` rust
#[non_exhaustive]pub enum Status {
    Pending,
    Running,
    Waiting,
    Completed,
    Failed,
    Cancelled,
}
```

How far a run has come.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Pending"></a>

### Pending

The run has started and is waiting for its first advance.

<a id="variant.Running"></a>

### Running

A worker is advancing the run.

<a id="variant.Waiting"></a>

### Waiting

The run is sleeping, waiting for a token, or waiting to try a step again.

<a id="variant.Completed"></a>

### Completed

The workflow’s `handle` method returned successfully.

<a id="variant.Failed"></a>

### Failed

The workflow returned an error or broke a rule that the runtime checks.

<a id="variant.Cancelled"></a>

### Cancelled

[`cancel`](fn.cancel.md "fn laravel::workflow::cancel") stopped the run.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#136)

### `impl Status`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#141)

#### `pub const fn as_str(self) -> &'static str`

The status’s name, as a store may save it.

The names are `pending`, `running`, `waiting`, `completed`, `failed`, and `cancelled`.

<a id="method.from_name"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#155)

#### `pub fn from_name(name: &str) -> Option<Status>`

Parse a status from the name that [`as_str`](#method.as_str "method laravel::workflow::Status::as_str") returns, or return `None` for an unknown name.

<a id="method.has_ended"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#169)

#### `pub const fn has_ended(self) -> bool`

Whether the run has completed, failed, or been cancelled, so nothing advances it again.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Clone for Status`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

#### `fn clone(&self) -> Status`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Copy for Status`

<a id="impl-Debug-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Debug for Status`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#174)

### `impl Display for Status`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#175)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Eq for Status`

<a id="impl-Hash-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Hash for Status`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl PartialEq for Status`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

#### `fn eq(&self, other: &Status) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl Serialize for Status`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Status"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow.rs#118)

### `impl StructuralPartialEq for Status`
