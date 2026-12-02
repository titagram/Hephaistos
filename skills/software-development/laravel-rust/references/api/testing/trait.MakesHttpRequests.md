> Laravel Rust 0.1.4 · `laravel::testing::MakesHttpRequests` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/trait.MakesHttpRequests.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#50)

[laravel](../index.md)::[testing](index.md)

# Trait MakesHttpRequests 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#50)

``` rust
pub trait MakesHttpRequests {
    // Required method
    fn request(&self, method: Method, uri: impl AsRef<str>) -> TestRequest;

    // Provided methods
    fn get(&self, uri: impl AsRef<str>) -> TestRequest { ... }
    fn post(&self, uri: impl AsRef<str>) -> TestRequest { ... }
    fn put(&self, uri: impl AsRef<str>) -> TestRequest { ... }
    fn patch(&self, uri: impl AsRef<str>) -> TestRequest { ... }
    fn delete(&self, uri: impl AsRef<str>) -> TestRequest { ... }
}
```

Sends requests to the application in tests, without opening a socket.

Each method returns a [`TestRequest`](struct.TestRequest.md "struct laravel::testing::TestRequest") to customize and await. The methods live on this trait rather than on [`Application`](../foundation/struct.Application.md "struct laravel::foundation::Application") itself, so tests import the trait, usually through [`testing::prelude`](prelude/index.md "mod laravel::testing::prelude").

``` rust
use laravel::testing::MakesHttpRequests;

app.get("/posts").await.assert_ok().assert_see("Posts");
```

A URI with a scheme, such as `https://example.com/users`, is a full URL. Any other URI is a path, with or without its leading `/`, so `users` requests `/users`. A request to a path goes to the scheme, host, and port in `APP_URL`. When the request has a `Host` header, it goes to that host instead, with `APP_URL`’s scheme.

Requests come from `127.0.0.1` and send `Sec-Fetch-Site: same-origin`, as a browser does on the application’s own pages, so CSRF protection lets them through. To test the protection, send `sec-fetch-site: cross-site` with [`header`](struct.TestRequest.md#method.header "method laravel::testing::TestRequest::header").

<a id="panics"></a>

## [§](#panics)Panics

Each method panics when the URI is invalid.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.request"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#53)

#### `fn request(&self, method: Method, uri: impl AsRef<str>) -> TestRequest`

Send a request with any method to the application.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#57)

#### `fn get(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `GET` request to the application.

<a id="method.post"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#63)

#### `fn post(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `POST` request to the application.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#69)

#### `fn put(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `PUT` request to the application.

<a id="method.patch"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#75)

#### `fn patch(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `PATCH` request to the application.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#81)

#### `fn delete(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `DELETE` request to the application.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-MakesHttpRequests-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#86)

### `impl MakesHttpRequests for Application`
