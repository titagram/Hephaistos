> Laravel Rust 0.1.4 · `laravel::http::Download` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Download.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#36)

[laravel](../index.md)::[http](index.md)

# Struct Download 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#36)

``` rust
pub struct Download { /* private fields */ }
```

A download of content that the application generates, such as an export, a PDF, or a zip of a user’s files. The content type comes from the download’s file name unless you set one with [`content_type`](#method.content_type "method laravel::http::Download::content_type").

``` rust
use laravel::http::Download;
use laravel::stream::{self, StreamExt};

async fn invoice() -> Download {
    Download::new("Invoice 1234.pdf", pdf_bytes())
}

async fn export() -> Download {
    // Each row is sent as soon as it's made, so the export never has to fit in memory...
    let rows = stream::iter(["name,email\n", "Taylor,taylor@laravel.com\n"]);

    Download::stream("users.csv", rows)
}
```

For a file that’s already on disk, use [`File::download`](struct.File.md#method.download "associated function laravel::http::File::download") instead, which also answers range requests.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#42)

### `impl Download`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#43)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> Download`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#43)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> Download`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#43)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> Download`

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

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#43)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Download`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#49)

#### `pub fn new(name: impl Into<String>, contents: impl Into<Body>) -> Download`

A download of content the application already has: bytes, a string, or any other body, such as `Body::from_stream` over a stream that may fail partway through. The content type comes from `name`, and a non-ASCII name works as it does for [`File::name`](struct.File.md#method.name "method laravel::http::File::name").

<a id="method.stream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#59)

#### `pub fn stream<S>(name: impl Into<String>, chunks: S) -> Download`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, \<S as [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\>::[Item](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#associatedtype.Item): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Bytes](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html)\>,

A download of content that’s made as it’s sent, chunk by chunk, such as the rows of an export.

<a id="method.try_stream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#71)

#### `pub fn try_stream<S, T, E>(name: impl Into<String>, chunks: S) -> Download`

where S: [Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)\<Item = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, E\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Bytes](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.Bytes.html)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](../struct.Error.md)\>,

A download made from a stream that can fail, such as rows read with a model’s [`cursor`](../db/struct.Builder.md#method.cursor). When the stream fails, Laravel reports the first error and ends the response early. The browser then marks the download as failed rather than saving a file that looks complete.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#84)

#### `pub fn content_type(self, content_type: impl Into<String>) -> Download`

Send this content type instead of the one the file name suggests. A content type that isn’t a valid header value turns the response into a `500`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#107)

### `impl Debug for Download`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#108)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-Download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#90)

### `impl IntoResponse for Download`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#91)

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
