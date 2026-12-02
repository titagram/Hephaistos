> Laravel Rust 0.1.4 · `laravel::config::reverb::RateLimit` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/struct.RateLimit.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#232)

[laravel](../../index.md)::[config](../index.md)::[reverb](index.md)

# Struct RateLimit 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#232)

``` rust
pub struct RateLimit {
    pub max_attempts: u32,
    pub decay: ExactDuration,
    pub terminate: bool,
}
```

How many messages a connection may send in each window.

<a id="fields"></a>

## Fields

<a id="structfield.max_attempts"></a>

[§](#structfield.max_attempts)`max_attempts: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

How many messages a connection may send in one window.

<a id="structfield.decay"></a>

[§](#structfield.decay)`decay: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long each window lasts, starting from the window’s first message.

<a id="structfield.terminate"></a>

[§](#structfield.terminate)`terminate: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether to close a connection that goes over the limit, instead of answering each extra message with an error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RateLimit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

### `impl Clone for RateLimit`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

#### `fn clone(&self) -> RateLimit`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RateLimit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

### `impl Debug for RateLimit`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-RateLimit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

### `impl Eq for RateLimit`

<a id="impl-PartialEq-for-RateLimit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

### `impl PartialEq for RateLimit`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

#### `fn eq(&self, other: &RateLimit) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-RateLimit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#231)

### `impl StructuralPartialEq for RateLimit`
