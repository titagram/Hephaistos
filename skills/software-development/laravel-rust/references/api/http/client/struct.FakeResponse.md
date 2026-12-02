> Laravel Rust 0.1.4 · `laravel::http::client::FakeResponse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.FakeResponse.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#265)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct FakeResponse 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#265)

``` rust
pub struct FakeResponse { /* private fields */ }
```

A fake response’s status, headers, and body.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FakeResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#271)

### `impl FakeResponse`

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#278)

#### `pub fn status(self, status: impl IntoStatusCode) -> FakeResponse`

Respond with this status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode").

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a status code.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#289)

#### `pub fn json(self, body: impl Serialize) -> FakeResponse`

Respond with a JSON body.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the body can’t be serialized as JSON.

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#297)

#### `pub fn body(self, body: impl Into<Bytes>) -> FakeResponse`

Respond with a raw body.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#308)

#### `pub fn header(self, name: &str, value: &str) -> FakeResponse`

Respond with a header, replacing any with the same name.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the name or value isn’t a valid header.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#263)

### `impl Clone for FakeResponse`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#263)

#### `fn clone(&self) -> FakeResponse`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#263)

### `impl Debug for FakeResponse`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#263)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-FakeResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#320)

### `impl Default for FakeResponse`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#321)

#### `fn default() -> FakeResponse`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3CFakeResponse%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#402)

### `impl From<FakeResponse> for FakeHandler`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/fake.rs#403)

#### `fn from(response: FakeResponse) -> FakeHandler`

Converts to this type from the input type.
