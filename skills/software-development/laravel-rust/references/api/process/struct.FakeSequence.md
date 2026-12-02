> Laravel Rust 0.1.4 · `laravel::process::FakeSequence` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.FakeSequence.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#353)

[laravel](../index.md)::[process](index.md)

# Struct FakeSequence 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#353)

``` rust
pub struct FakeSequence(/* private fields */);
```

Successive results for a faked command, from [`sequence`](fn.sequence.md "fn laravel::process::sequence").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-FakeSequence"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#352)

### `impl Debug for FakeSequence`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#352)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CFakeSequence%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#384)

### `impl From<FakeSequence> for FakeHandler`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#385)

#### `fn from(sequence: FakeSequence) -> FakeHandler`

Converts to this type from the input type.
