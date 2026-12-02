> Laravel Rust 0.1.4 · `laravel::config::cors::OriginPattern` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cors/struct.OriginPattern.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#117)

[laravel](../../index.md)::[config](../index.md)::[cors](index.md)

# Struct OriginPattern 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#117)

``` rust
pub struct OriginPattern { /* private fields */ }
```

A regular expression that matches origins allowed to call the application, such as `OriginPattern::new(r"https://(.+\.)?example\.com")`.

The pattern must match the whole origin, as if it began with `^` and ended with `$`. So the pattern `https://example\.com` doesn’t allow `https://example.com.attacker.dev`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-OriginPattern"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#122)

### `impl OriginPattern`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#132)

#### `pub fn new(pattern: &str) -> OriginPattern`

Compiles a pattern in the [`regex`](https://docs.rs/regex) crate’s syntax.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the pattern isn’t a valid regular expression. Config files run when the application starts, so this panic happens at startup, not while the application serves requests.

<a id="method.matches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#150)

#### `pub fn matches(&self, origin: &str) -> bool`

Returns whether the whole origin matches the pattern.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#156)

#### `pub fn as_str(&self) -> &str`

Returns the pattern as it was given, without the anchors that `new` adds.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OriginPattern"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#116)

### `impl Clone for OriginPattern`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#116)

#### `fn clone(&self) -> OriginPattern`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OriginPattern"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#169)

### `impl Debug for OriginPattern`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#170)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-OriginPattern"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#167)

### `impl Eq for OriginPattern`

<a id="impl-PartialEq-for-OriginPattern"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#161)

### `impl PartialEq for OriginPattern`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#162)

#### `fn eq(&self, other: &OriginPattern) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)
