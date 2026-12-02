> Laravel Rust 0.1.4 · `laravel::http::JsonStream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.JsonStream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#221)

[laravel](../index.md)::[http](index.md)

# Struct JsonStream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#221)

``` rust
pub struct JsonStream { /* private fields */ }
```

A JSON array sent as its items are made, such as the rows of a large query, so the items never have to be in memory all at once.

``` rust
use laravel::http::JsonStream;

async fn users() -> JsonStream {
    // Sends {"users":[{"name":"Taylor"},...]}...
    JsonStream::new(every_user()).key("users")
}
```

For a stream that can fail, such as a model’s [`cursor`](../db/struct.Builder.md#method.cursor), use [`try_new`](#method.try_new "associated function laravel::http::JsonStream::try_new"). When the stream fails or an item can’t be serialized, Laravel reports the error and ends the response early. The client then sees broken JSON rather than a list that looks complete.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-JsonStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#227)

### `impl JsonStream`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#228)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> JsonStream`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#228)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> JsonStream`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#228)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> JsonStream`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name, including one the response would otherwise send:

``` rust
use laravel::view::{View, view};

async fn report() -> View {
    view("reports.show", ()).with_header("cache-control", "no-store")
}
```

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#228)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> JsonStream`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#231)

#### `pub fn new<S>(items: S) -> JsonStream`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, \<S as [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\>::[Item](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#associatedtype.Item): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

Send the items as a JSON array.

<a id="method.try_new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#254)

#### `pub fn try_new<S, T, E>(items: S) -> JsonStream`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\<Item = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, E\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html), E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](../struct.Error.md)\>,

Send the items of a stream that can fail, such as a model’s rows, as a JSON array:

``` rust
use laravel::http::JsonStream;

async fn users() -> JsonStream {
    // Such as User::query().cursor()...
    JsonStream::try_new(cursor())
}
```

When the stream fails, Laravel reports the first error and ends the response early.

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#287)

#### `pub fn key(self, key: impl Into<String>) -> JsonStream`

Send the array as the value of a key in an object, such as `{"users":[...]}`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-JsonStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#315)

### `impl Debug for JsonStream`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#316)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-JsonStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#293)

### `impl IntoResponse for JsonStream`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#294)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](struct.Response.md "struct laravel::http::Response"). [Read more](trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.
