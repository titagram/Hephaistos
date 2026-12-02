> Laravel Rust 0.1.4 · `laravel::url::signed_route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/fn.signed_route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#44)

[laravel](../index.md)::[url](index.md)

# Function signed_route 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#44)

``` rust
pub fn signed_route<H, T>(
    handler: H,
    parameters: impl RouteParams,
) -> Result<String, Error>where
    H: RouteHandler<T>,
```

The signed absolute URL of the route a handler handles. Laravel builds the URL as [`url::route`](fn.route.md "fn laravel::url::route") does, and adds a `signature` query parameter.

The signature covers the scheme, host, path, and query string, so changing any part of the URL, such as a parameter, invalidates it. Laravel checks a request against the scheme and host it arrived with, as [trusted proxies](../http/struct.MiddlewareConfig.md#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies") report them.

Protect the route with [`ValidateSignature`](../http/middleware/struct.ValidateSignature.md "struct laravel::http::middleware::ValidateSignature"):

``` rust
// An absolute URL ending in /unsubscribe/1?signature=…...
let url = laravel::url::signed_route(newsletter::unsubscribe, 1)?;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails as [`url::route`](fn.route.md "fn laravel::url::route") does. It also fails when there’s no `APP_KEY` to sign with, or when a parameter is named `signature` or `expires`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application [`Context`](../context/struct.Context.md "struct laravel::context::Context").
