> Laravel Rust 0.1.4 · `laravel::auth::social::Email` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.Email.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#217)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct Email 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#217)

``` rust
pub struct Email {
    pub address: String,
    pub verified: bool,
}
```

An email address, and whether the provider verified that the user owns it.

<a id="fields"></a>

## Fields

<a id="structfield.address"></a>

[§](#structfield.address)`address: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The address.

<a id="structfield.verified"></a>

[§](#structfield.verified)`verified: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the provider verified the address.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

### `impl Clone for Email`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

### `impl Debug for Email`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

### `impl Eq for Email`

<a id="impl-PartialEq-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

### `impl PartialEq for Email`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

#### `fn eq(&self, other: &Self) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#216)

### `impl StructuralPartialEq for Email`
