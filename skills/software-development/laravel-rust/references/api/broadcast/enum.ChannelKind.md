> Laravel Rust 0.1.4 · `laravel::broadcast::ChannelKind` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/enum.ChannelKind.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#72)

[laravel](../index.md)::[broadcast](index.md)

# Enum ChannelKind 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#72)

``` rust
pub enum ChannelKind {
    Public,
    Private,
    Presence,
}
```

Who may subscribe to a [`Channel`](struct.Channel.md "struct laravel::broadcast::Channel").

<a id="variants"></a>

## Variants

<a id="variant.Public"></a>

### Public

Anyone may subscribe.

<a id="variant.Private"></a>

### Private

Subscriptions require authorization.

<a id="variant.Presence"></a>

### Presence

Subscriptions require authorization, and subscribers see who else is subscribed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl Clone for ChannelKind`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

#### `fn clone(&self) -> ChannelKind`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl Copy for ChannelKind`

<a id="impl-Debug-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl Debug for ChannelKind`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl Eq for ChannelKind`

<a id="impl-Hash-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl Hash for ChannelKind`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl PartialEq for ChannelKind`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

#### `fn eq(&self, other: &ChannelKind) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ChannelKind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#71)

### `impl StructuralPartialEq for ChannelKind`
