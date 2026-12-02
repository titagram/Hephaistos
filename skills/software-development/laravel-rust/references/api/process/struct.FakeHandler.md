> Laravel Rust 0.1.4 · `laravel::process::FakeHandler` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.FakeHandler.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#358)

[laravel](../index.md)::[process](index.md)

# Struct FakeHandler 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#358)

``` rust
pub struct FakeHandler(/* private fields */);
```

A fake for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with"), made from a string of output, a [`result`](fn.result.md "fn laravel::process::result"), a [`sequence`](fn.sequence.md "fn laravel::process::sequence"), or a closure that returns a result.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#357)

### `impl Clone for FakeHandler`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#357)

#### `fn clone(&self) -> FakeHandler`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#402)

### `impl Debug for FakeHandler`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#403)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#372)

### `impl From<&str> for FakeHandler`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#373)

#### `fn from(output: &str) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CF%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#390)

### impl\<F, R\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<F\> for [FakeHandler](struct.FakeHandler.md)

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(&[Invocation](struct.Invocation.md)) -\> R + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, R: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[FakeResult](struct.FakeResult.md)\>,

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#395)

#### `fn from(callback: F) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CFakeResult%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#366)

### `impl From<FakeResult> for FakeHandler`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#367)

#### `fn from(result: FakeResult) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CFakeSequence%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#384)

### `impl From<FakeSequence> for FakeHandler`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#385)

#### `fn from(sequence: FakeSequence) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#378)

### `impl From<String> for FakeHandler`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#379)

#### `fn from(output: String) -> FakeHandler`

Converts to this type from the input type.
