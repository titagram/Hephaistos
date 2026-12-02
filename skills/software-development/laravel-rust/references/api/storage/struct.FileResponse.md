> Laravel Rust 0.1.4 · `laravel::storage::FileResponse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/struct.FileResponse.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#46)

[laravel](../index.md)::[storage](index.md)

# Struct FileResponse 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#46)

``` rust
pub struct FileResponse { /* private fields */ }
```

A response that sends a file from a disk, which [`Disk::download`](struct.Disk.md#method.download "method laravel::storage::Disk::download") and [`Disk::response`](struct.Disk.md#method.response "method laravel::storage::Disk::response") return.

Return it from a handler. The response reads the file after the handler returns, and a missing file gets a `404`. The response supports `HEAD` requests and a single byte range, and it streams the file without reading it into memory.

``` rust
use laravel::storage::{self, FileResponse};

pub async fn show() -> laravel::Result<FileResponse> {
    Ok(storage::download("invoices/1042.pdf")?.name("invoice.pdf"))
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FileResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#54)

### `impl FileResponse`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#57)

#### `pub fn name(self, name: impl Into<String>) -> FileResponse`

Sets the filename that the browser shows and saves the file as. Defaults to the last segment of the file’s path.

<a id="method.content_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#64)

#### `pub fn content_type(self, content_type: impl Into<String>) -> FileResponse`

Sets the `Content-Type` instead of the type that the disk reports. When neither is set, the response sends `application/octet-stream`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FileResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#44)

### `impl Clone for FileResponse`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#44)

#### `fn clone(&self) -> FileResponse`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FileResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#44)

### `impl Debug for FileResponse`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#44)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-FileResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#156)

### `impl IntoResponse for FileResponse`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#157)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.
