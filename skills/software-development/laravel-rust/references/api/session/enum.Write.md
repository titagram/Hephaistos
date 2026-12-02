> Laravel Rust 0.1.4 · `laravel::session::Write` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/enum.Write.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#125)

[laravel](../index.md)::[session](index.md)

# Enum Write 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#125)

``` rust
pub enum Write {
    Existing,
    New,
}
```

Whether a [`SessionStore::write`](trait.SessionStore.md#tymethod.write "method laravel::session::SessionStore::write") saves a session that the request read, or a new session.

<a id="variants"></a>

## Variants

<a id="variant.Existing"></a>

### Existing

The request read the session from the store, though another request may have destroyed the session since.

<a id="variant.New"></a>

### New

The session is new, or has a regenerated ID, so the store hasn’t seen it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl Clone for Write`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

#### `fn clone(&self) -> Write`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl Copy for Write`

<a id="impl-Debug-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl Debug for Write`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl Eq for Write`

<a id="impl-PartialEq-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl PartialEq for Write`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

#### `fn eq(&self, other: &Write) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#124)

### `impl StructuralPartialEq for Write`
