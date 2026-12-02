> Laravel Rust 0.1.4 · `laravel::http::client::FakeHandler` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.FakeHandler.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#358)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct FakeHandler 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#358)

``` rust
pub struct FakeHandler(/* private fields */);
```

A fake for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with").

Status numbers, strings, JSON values, [`FakeResponse`](struct.FakeResponse.md "struct laravel::http::client::FakeResponse")s, [`Sequence`](struct.Sequence.md "struct laravel::http::client::Sequence")s, and closures that receive the [`Request`](struct.Request.md "struct laravel::http::client::Request") convert into it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#357)

### `impl Clone for FakeHandler`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#357)

#### `fn clone(&self) -> FakeHandler`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#391)

### `impl Debug for FakeHandler`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#392)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#437)

### `impl From<&str> for FakeHandler`

A `200` with this body.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#438)

#### `fn from(body: &str) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CF%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#458)

### impl\<F, R\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<F\> for [FakeHandler](struct.FakeHandler.md)

where F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(&[Request](struct.Request.md)) -\> R + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, R: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[FakeHandler](struct.FakeHandler.md)\>,

A closure that receives the request and returns a fake.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#463)

#### `fn from(respond: F) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CFakeResponse%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#402)

### `impl From<FakeResponse> for FakeHandler`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#403)

#### `fn from(response: FakeResponse) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CSequence%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#408)

### `impl From<Sequence> for FakeHandler`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#409)

#### `fn from(sequence: Sequence) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CStatusCode%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#430)

### `impl From<StatusCode> for FakeHandler`

An empty response with this status.

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#431)

#### `fn from(status: StatusCode) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#444)

### `impl From<String> for FakeHandler`

A `200` with this body.

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#445)

#### `fn from(body: String) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CValue%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#451)

### `impl From<Value> for FakeHandler`

A `200` with this JSON body.

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#452)

#### `fn from(body: Value) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3Cu16%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#422)

### `impl From<u16> for FakeHandler`

An empty response with this status.

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#424)

#### `fn from(status: u16) -> FakeHandler`

Converts to this type from the input type.
