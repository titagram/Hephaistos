> Laravel Rust 0.1.4 · `laravel::http::File` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.File.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#36)

[laravel](../index.md)::[http](index.md)

# Struct File 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#36)

``` rust
pub struct File { /* private fields */ }
```

A file on disk, sent as a response. The content type comes from the file’s extension. `File` answers conditional and range requests, so browsers can cache the file and resume downloads.

A relative path, such as `storage/invoices/1234.pdf`, resolves against the application’s [base path](../config/app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path"). An absolute path is used as it is.

``` rust
use laravel::http::File;

async fn invoice() -> File {
    File::new("storage/invoices/1234.pdf") // Shown in the browser...
}

async fn report() -> File {
    File::download("storage/reports/q3.pdf").name("Q3 Report.pdf")
}
```

A file that doesn’t exist responds with a `404`. For content that isn’t a file on disk, such as a generated CSV, use [`Download`](struct.Download.md "struct laravel::http::Download") instead.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-File"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#44)

### `impl File`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#45)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> File`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#45)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> File`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#45)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> File`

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

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#45)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> File`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#48)

#### `pub fn new(path: impl Into<PathBuf>) -> File`

A file to show in the browser, such as an image or a PDF.

<a id="method.download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#60)

#### `pub fn download(path: impl Into<PathBuf>) -> File`

A file to download. The browser saves it under the file’s own name unless you give it another [`name`](#method.name "method laravel::http::File::name").

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#69)

#### `pub fn name(self, name: impl Into<String>) -> File`

Set the name the browser gives the file, such as when saving it. A name such as `Résumé.pdf` is sent as it is, along with a transliterated `Resume.pdf` for older browsers.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#78)

#### `pub fn content_type(self, content_type: impl Into<String>) -> File`

Send this content type, such as `application/pdf`, instead of the one the file’s extension suggests. Use it for a file stored without an extension or under a random name. A content type that isn’t a valid header value turns the response into a `500`.

<a id="method.delete_after_send"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#85)

#### `pub const fn delete_after_send(self) -> File`

Delete a temporary file after sending it, or after the client disconnects. Header-only responses, `304 Not Modified` responses, and error responses keep the file.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-File"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#34)

### `impl Clone for File`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#34)

#### `fn clone(&self) -> File`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-File"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#34)

### `impl Debug for File`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#34)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-File"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#240)

### `impl IntoResponse for File`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#241)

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
