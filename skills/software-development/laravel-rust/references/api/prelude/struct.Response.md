> Laravel Rust 0.1.4 · `laravel::prelude::Response` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Response.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#28)

[laravel](../index.md)::[prelude](index.md)

# Struct Response 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#28)

``` rust
pub struct Response(/* private fields */);
```

An HTTP response. Anything a handler returns becomes one, and middleware get one from `next.run(request)`.

``` rust
use laravel::http::{Response, StatusCode};

fn gone() -> Response {
    Response::new("This page is gone.").with_status(StatusCode::GONE)
}
```

`Response` dereferences to the `http` crate’s response type, which Axum also uses, so its methods such as `headers_mut()`, `status()`, and `extensions()` work here too.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#30)

### `impl Response`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#33)

#### `pub fn new(response: impl IntoResponse) -> Response`

A response from anything that implements [`IntoResponse`](../http/trait.IntoResponse.md "trait laravel::http::IntoResponse"), such as a string, a `(StatusCode, body)` tuple, or a view.

<a id="method.from_http"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#38)

#### `pub const fn from_http(response: Response<Body>) -> Response`

Wrap a response from the `http` crate, the type that Axum and tower use.

<a id="method.into_http"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#44)

#### `pub fn into_http(self) -> Response<Body>`

Unwrap into the `http` crate’s response, the type that Axum and tower use.

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#48)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#48)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#48)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> Response`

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

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#48)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#56)

#### `pub fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a valid status code.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#66)

#### `pub fn with(self, key: impl Into<String>, value: impl Serialize) -> Response`

Flash data to the session for the next request, as [`Redirect::with`](../http/struct.Redirect.md#method.with "method laravel::http::Redirect::with") does. Use it for a response that leads to another page without being a redirect.

Flashing needs the session that the `web` group starts. On other routes, the response drops the data and logs a warning.

<a id="deref-methods-Response%3CBody%3E"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>\>

<a id="deref-methods-Response%3CBody%3E-1"></a>

<a id="method.status"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#284)

#### `pub fn status(&self) -> StatusCode`

Returns the `StatusCode`.

<a id="examples"></a>

##### [§](#examples)Examples

``` rust
let response: Response<()> = Response::default();
assert_eq!(response.status(), StatusCode::OK);
```

<a id="method.status_mut"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#299)

#### `pub fn status_mut(&mut self) -> &mut StatusCode`

Returns a mutable reference to the associated `StatusCode`.

<a id="examples-1"></a>

##### [§](#examples-1)Examples

``` rust
let mut response: Response<()> = Response::default();
*response.status_mut() = StatusCode::CREATED;
assert_eq!(response.status(), StatusCode::CREATED);
```

<a id="method.version"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#313)

#### `pub fn version(&self) -> Version`

Returns a reference to the associated version.

<a id="examples-2"></a>

##### [§](#examples-2)Examples

``` rust
let response: Response<()> = Response::default();
assert_eq!(response.version(), Version::HTTP_11);
```

<a id="method.version_mut"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#328)

#### `pub fn version_mut(&mut self) -> &mut Version`

Returns a mutable reference to the associated version.

<a id="examples-3"></a>

##### [§](#examples-3)Examples

``` rust
let mut response: Response<()> = Response::default();
*response.version_mut() = Version::HTTP_2;
assert_eq!(response.version(), Version::HTTP_2);
```

<a id="method.headers"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#342)

#### `pub fn headers(&self) -> &HeaderMap`

Returns a reference to the associated header field map.

<a id="examples-4"></a>

##### [§](#examples-4)Examples

``` rust
let response: Response<()> = Response::default();
assert!(response.headers().is_empty());
```

<a id="method.headers_mut"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#358)

#### `pub fn headers_mut(&mut self) -> &mut HeaderMap`

Returns a mutable reference to the associated header field map.

<a id="examples-5"></a>

##### [§](#examples-5)Examples

``` rust
let mut response: Response<()> = Response::default();
response.headers_mut().insert(HOST, HeaderValue::from_static("world"));
assert!(!response.headers().is_empty());
```

<a id="method.extensions"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#372)

#### `pub fn extensions(&self) -> &Extensions`

Returns a reference to the associated extensions.

<a id="examples-6"></a>

##### [§](#examples-6)Examples

``` rust
let response: Response<()> = Response::default();
assert!(response.extensions().get::<i32>().is_none());
```

<a id="method.extensions_mut"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#388)

#### `pub fn extensions_mut(&mut self) -> &mut Extensions`

Returns a mutable reference to the associated extensions.

<a id="examples-7"></a>

##### [§](#examples-7)Examples

``` rust
let mut response: Response<()> = Response::default();
response.extensions_mut().insert("hello");
assert_eq!(response.extensions().get(), Some(&"hello"));
```

<a id="method.body"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#402)

#### `pub fn body(&self) -> &T`

Returns a reference to the associated HTTP body.

<a id="examples-8"></a>

##### [§](#examples-8)Examples

``` rust
let response: Response<String> = Response::default();
assert!(response.body().is_empty());
```

<a id="method.body_mut"></a>

[Source](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/src/http/response.rs.html#417)

#### `pub fn body_mut(&mut self) -> &mut T`

Returns a mutable reference to the associated HTTP body.

<a id="examples-9"></a>

##### [§](#examples-9)Examples

``` rust
let mut response: Response<String> = Response::default();
response.body_mut().push_str("hello world");
assert!(!response.body().is_empty());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#105)

### `impl Debug for Response`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#106)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#26)

### `impl Default for Response`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#26)

#### `fn default() -> Response`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#85)

### `impl Deref for Response`

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#86)

#### `type Target = Response<Body>`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#88)

#### `fn deref(&self) -> &<Response as Deref>::Target`

Dereferences the value.

<a id="impl-DerefMut-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#93)

### `impl DerefMut for Response`

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#94)

#### `fn deref_mut(&mut self) -> &mut <Response as Deref>::Target`

Mutably dereferences the value.

<a id="impl-IntoResponse-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#131)

### `impl IntoResponse for Response`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#132)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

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

<a id="impl-IntoResponse-for-Response-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#99)

### `impl IntoResponse for Response`

<a id="method.into_response-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/response.rs#100)

#### `fn into_response(self) -> Response<Body>`

Create a response.
