> Laravel Rust 0.1.4 · `laravel::workflow::store::Lease` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/store/struct.Lease.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#386)

[laravel](../../index.md)::[workflow](../index.md)::[store](index.md)

# Struct Lease 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#386)

``` rust
pub struct Lease(/* private fields */);
```

Identifies one advance’s lease on a workflow run.

[`Store::claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") returns a `Lease` when a caller claims a run, and the store’s in-advance write methods ([`record`](trait.Store.md#tymethod.record "method laravel::workflow::store::Store::record"), [`wait`](trait.Store.md#tymethod.wait "method laravel::workflow::store::Store::wait"), [`stop_waiting`](trait.Store.md#tymethod.stop_waiting "method laravel::workflow::store::Store::stop_waiting"), [`set_attributes`](trait.Store.md#tymethod.set_attributes "method laravel::workflow::store::Store::set_attributes"), [`renew`](trait.Store.md#tymethod.renew "method laravel::workflow::store::Store::renew"), and [`release`](trait.Store.md#tymethod.release "method laravel::workflow::store::Store::release")) carry it back so a stalled advance whose lease expired can’t overwrite a newer advance’s work.

Each [`claim`](trait.Store.md#tymethod.claim "method laravel::workflow::store::Store::claim") must return a distinct token, such as a generated UUID via [`Lease::generate`](#method.generate "associated function laravel::workflow::store::Lease::generate") or an incrementing counter wrapped with [`Lease::new`](#method.new "associated function laravel::workflow::store::Lease::new").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#388)

### `impl Lease`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#391)

#### `pub fn new(token: impl Into<String>) -> Lease`

Wrap a store-defined fencing token, such as a version counter or random ID.

<a id="method.generate"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#397)

#### `pub fn generate() -> Lease`

Generate a unique time-ordered UUID token for a new lease.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#403)

#### `pub fn as_str(&self) -> &str`

The token’s text, as a store saves and compares it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3Cstr%3E-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#414)

### `impl AsRef<str> for Lease`

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#415)

#### `fn as_ref(&self) -> &str`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl Clone for Lease`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

#### `fn clone(&self) -> Lease`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl Debug for Lease`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#408)

### `impl Display for Lease`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#409)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl Eq for Lease`

<a id="impl-Hash-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl Hash for Lease`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl PartialEq for Lease`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

#### `fn eq(&self, other: &Lease) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Lease"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/store.rs#385)

### `impl StructuralPartialEq for Lease`
