> Laravel Rust 0.1.4 · `laravel::prelude::IntoResponse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.IntoResponse.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#52)

[laravel](../index.md)::[prelude](index.md)

# Trait IntoResponse 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#52)

``` rust
pub trait IntoResponse: Sized {
    // Required method
    fn into_response(self) -> Response;

    // Provided methods
    fn with_status(self, status: impl IntoStatusCode) -> Response { ... }
    fn with_cookie(self, cookie: impl Into<Cookie>) -> Response { ... }
    fn without_cookie(self, cookie: impl Into<Removal>) -> Response { ... }
    fn with_header<K, V>(self, name: K, value: V) -> Response
       where K: TryInto<HeaderName>,
             V: TryInto<HeaderValue> { ... }
    fn with_headers<K, V>(
        self,
        headers: impl IntoIterator<Item = (K, V)>,
    ) -> Response
       where K: TryInto<HeaderName>,
             V: TryInto<HeaderValue> { ... }
}
```

A value that a handler can return, such as a string, `Json`, a tuple with a status code or headers, a view, a redirect, or a `laravel::Result` of any of these. `into_response` turns the value into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"), and the cookie and header methods turn it into a `Response` as they add to it.

``` rust
use laravel::http::{IntoResponse, Json, Response, StatusCode};

async fn status() -> Response {
    Json(["ok"]).with_header("cache-control", "no-store")
}

fn queued() -> Response {
    (StatusCode::ACCEPTED, "Queued").into_response()
}
```

You may implement `IntoResponse` for a response type of your own:

``` rust
use laravel::http::{IntoResponse, Json, Response, StatusCode};
use serde::Serialize;

pub struct Accepted<T>(pub T);

impl<T: Serialize> IntoResponse for Accepted<T> {
    fn into_response(self) -> Response {
        (StatusCode::ACCEPTED, Json(self.0)).into_response()
    }
}
```

The framework’s response types, such as [`Redirect`](../http/struct.Redirect.md "struct laravel::http::Redirect") and [`File`](../http/struct.File.md "struct laravel::http::File"), have their own cookie and header methods, which return the same type instead of a `Response`. [`laravel::prelude`](index.md) exports this trait.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#62)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response").

``` rust
use laravel::http::{IntoResponse, StatusCode};

let response = (StatusCode::ACCEPTED, "Queued").into_response();

assert_eq!(response.status(), StatusCode::ACCEPTED);
```

<a id="provided-methods"></a>

## Provided Methods

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`.

``` rust
use laravel::http::{IntoResponse, StatusCode};

let response = "Database unavailable".with_status(503);

assert_eq!(response.status(), StatusCode::SERVICE_UNAVAILABLE);
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a valid status code.

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain.

``` rust
use laravel::http::{IntoResponse, Json};

let response = Json(["ok"]).with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it.

``` rust
use laravel::http::IntoResponse;

let response = "Signed out".without_cookie("remember");
```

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

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#186)

### `impl IntoResponse for !`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#187)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-%26%5Bu8%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for &'static [u8]`

<a id="method.into_response-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for &'static str`

<a id="method.into_response-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-()"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for ()`

<a id="method.into_response-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Body`

<a id="method.into_response-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Box%3C%5Bu8%5D%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Box<[u8]>`

<a id="method.into_response-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Box%3Cstr%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Box<str>`

<a id="method.into_response-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-BytesMut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for BytesMut`

<a id="method.into_response-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Cow<'static, [u8]>`

<a id="method.into_response-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Cow<'static, str>`

<a id="method.into_response-9"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Parts`

<a id="method.into_response-10"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Redirect`

<a id="method.into_response-11"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#184)

### `impl IntoResponse for Response`

<a id="method.into_response-12"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#184)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for String`

<a id="method.into_response-13"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Vec%3Cu8%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Vec<u8>`

<a id="method.into_response-14"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Response%3CB%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#213)

### impl\<B\> [IntoResponse](../http/trait.IntoResponse.md) for [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<B\>

where [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<B\>: [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-15"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#217)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#243)

### impl\<K, V, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoResponse](../http/trait.IntoResponse.md) for \[[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

where \[[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]: [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-16"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#247)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#271)

### impl\<R\> [IntoResponse](../http/trait.IntoResponse.md) for [(R,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md),

<a id="method.into_response-17"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#272)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Sse%3CS%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#222)

### impl\<S\> [IntoResponse](../http/trait.IntoResponse.md) for [Sse](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/response/sse/struct.Sse.html)\<S\>

where [Sse](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/response/sse/struct.Sse.html)\<S\>: [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-18"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#226)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#277)

### impl\<T1, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-19"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#277)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#278)

### impl\<T1, T2, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-20"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#278)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#279)

### impl\<T1, T2, T3, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-21"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#279)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#280)

### impl\<T1, T2, T3, T4, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-22"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#280)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#281)

### impl\<T1, T2, T3, T4, T5, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-23"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#281)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#282)

### impl\<T1, T2, T3, T4, T5, T6, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-24"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#282)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#283)

### impl\<T1, T2, T3, T4, T5, T6, T7, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-25"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#283)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#284)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-26"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#284)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#285)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-27"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#285)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#286)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-28"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#286)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#287)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-29"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#287)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#288)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-30"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#288)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#289)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-31"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#289)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#290)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-32"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#290)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#291)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-33"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#291)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#292)

### impl\<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16, R\> [IntoResponse](../http/trait.IntoResponse.md) for [(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16, R)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where R: [IntoResponse](../http/trait.IntoResponse.md), (T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16, [Response](https://docs.rs/http/1.5.0/x86_64-unknown-linux-gnu/http/response/struct.Response.html)\<[Body](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/body/struct.Body.html)\>): [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-34"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#292)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#137)

### impl\<T, E\> [IntoResponse](../http/trait.IntoResponse.md) for [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, E\>

where T: [IntoResponse](../http/trait.IntoResponse.md), E: [IntoResponse](../http/trait.IntoResponse.md),

<a id="method.into_response-35"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#138)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Form%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#198)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for [Form](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/form/struct.Form.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.into_response-36"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#199)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Html%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#204)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for [Html](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/response/struct.Html.html)\<T\>

where [Html](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/response/struct.Html.html)\<T\>: [IntoResponse](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/response/into_response/trait.IntoResponse.html),

<a id="method.into_response-37"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#208)

#### `fn into_response(self) -> Response`

<a id="impl-IntoResponse-for-Json%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#192)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for [Json](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/json/struct.Json.html)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.into_response-38"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#193)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#237)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoResponse](../http/trait.IntoResponse.md) for &'static \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_response-39"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#238)

#### `fn into_response(self) -> Response`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#231)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoResponse](../http/trait.IntoResponse.md) for \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_response-40"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#232)

#### `fn into_response(self) -> Response`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoResponse-for-Bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Bytes`

<a id="impl-IntoResponse-for-Download"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/download.rs#90)

### `impl IntoResponse for Download`

<a id="impl-IntoResponse-for-Email"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#350)

### `impl IntoResponse for Email`

<a id="impl-IntoResponse-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Error`

<a id="impl-IntoResponse-for-EventStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#194)

### `impl IntoResponse for EventStream`

<a id="impl-IntoResponse-for-File"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/file.rs#240)

### `impl IntoResponse for File`

<a id="impl-IntoResponse-for-FileResponse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage/web.rs#156)

### `impl IntoResponse for FileResponse`

<a id="impl-IntoResponse-for-HeaderMap"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for HeaderMap`

<a id="impl-IntoResponse-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#56)

### `impl IntoResponse for laravel::view::Html`

<a id="impl-IntoResponse-for-JsonStream"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#293)

### `impl IntoResponse for JsonStream`

<a id="impl-IntoResponse-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#57)

### `impl IntoResponse for Message`

<a id="impl-IntoResponse-for-NoContent"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#46)

### `impl IntoResponse for NoContent`

<a id="impl-IntoResponse-for-Page"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#274)

### `impl IntoResponse for Page`

<a id="impl-IntoResponse-for-Redirect-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#146)

### `impl IntoResponse for laravel::http::Redirect`

<a id="impl-IntoResponse-for-Response-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#131)

### `impl IntoResponse for laravel::http::Response`

<a id="impl-IntoResponse-for-StatusCode"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for StatusCode`

<a id="impl-IntoResponse-for-Streamed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#113)

### `impl IntoResponse for Streamed`

<a id="impl-IntoResponse-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#291)

### `impl IntoResponse for View`

Renders the view, or the error that kept the view from rendering. The view’s name and data stay on the response for [`assert_view_is`](../testing/struct.TestResponse.md#method.assert_view_is) in tests.

<a id="impl-IntoResponse-for-Created%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/success.rs#25)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for [Created](../http/struct.Created.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="impl-IntoResponse-for-Json%3CT%3E-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/json.rs#56)

### impl\<T\> [IntoResponse](../http/trait.IntoResponse.md) for laravel::http::[Json](../http/struct.Json.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),
