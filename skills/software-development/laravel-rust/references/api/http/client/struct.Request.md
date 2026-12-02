> Laravel Rust 0.1.4 · `laravel::http::client::Request` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Request.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#12)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Request 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#12)

``` rust
pub struct Request { /* private fields */ }
```

A request as it was sent, with its final URL, headers, body, and files.

Fakes receive it, and they record it for assertions.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#28)

### `impl Request`

<a id="method.method"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#30)

#### `pub fn method(&self) -> &Method`

The request’s method.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#35)

#### `pub fn url(&self) -> &str`

The full URL, with the base URL, placeholders, and query parameters applied.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#40)

#### `pub fn header(&self, name: &str) -> Option<&str>`

A header’s value, if the request sent the header and its value is text.

<a id="method.has_header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#45)

#### `pub fn has_header(&self, name: &str, value: &str) -> bool`

Whether the request sent the header with exactly this value.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#50)

#### `pub fn headers(&self) -> &HeaderMap`

Every header the request sent, including the client’s `User-Agent`.

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#58)

#### `pub fn body(&self) -> &[u8] ⓘ`

The raw body.

The body is empty when the request had none, and for a multipart form. A multipart form’s fields are in [`data`](#method.data "method laravel::http::client::Request::data"), and its files are in [`files`](#method.files "method laravel::http::client::Request::files").

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#70)

#### `pub fn json<T>(&self) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The body decoded as JSON.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the body isn’t JSON of this type.

<a id="method.data"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#85)

#### `pub fn data(&self) -> Value`

The data of a JSON or form body, including a multipart form’s text fields, for quick checks in assertions.

Returns `Value::Null` when the request has no body, or when the body isn’t JSON or a form. A form’s fields come back as strings.

``` rust
request.data()["name"] == "Taylor"
```

<a id="method.files"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#100)

#### `pub fn files(&self) -> &[SentFile]`

The files attached to a multipart form, in the order they were attached.

<a id="method.has_file"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#108)

#### `pub fn has_file(&self, name: &str, file_name: &str) -> bool`

Whether the request attached a file with this file name under this field name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#11)

### `impl Clone for Request`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#11)

#### `fn clone(&self) -> Request`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#11)

### `impl Debug for Request`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/request.rs#11)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
