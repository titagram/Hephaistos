> Laravel Rust 0.1.4 · `laravel::http::client::Sequence` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Sequence.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#333)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Sequence 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#333)

``` rust
pub struct Sequence { /* private fields */ }
```

Fake responses given in order.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sequence"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#338)

### `impl Sequence`

<a id="method.push"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#340)

#### `pub fn push(self, response: impl Into<FakeHandler>) -> Sequence`

Give this response next, after those already pushed.

<a id="method.when_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#347)

#### `pub fn when_empty(self, response: impl Into<FakeHandler>) -> Sequence`

Give this response once the sequence has given every pushed response, instead of failing the request.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sequence"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

### `impl Clone for Sequence`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

#### `fn clone(&self) -> Sequence`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sequence"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

### `impl Debug for Sequence`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Sequence"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

### `impl Default for Sequence`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#331)

#### `fn default() -> Sequence`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3CSequence%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#408)

### `impl From<Sequence> for FakeHandler`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#409)

#### `fn from(sequence: Sequence) -> FakeHandler`

Converts to this type from the input type.
