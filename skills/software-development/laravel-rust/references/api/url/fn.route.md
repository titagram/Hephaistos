> Laravel Rust 0.1.4 · `laravel::url::route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/fn.route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#50)

[laravel](../index.md)::[url](index.md)

# Function route 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#50)

``` rust
pub fn route<H, T>(
    handler: H,
    parameters: impl RouteParams,
) -> Result<String, Error>where
    H: RouteHandler<T>,
```

The absolute URL of the route a handler handles.

The parameters fill the domain’s placeholders first, then the path’s. Pass a single value, a tuple of values in order, or `[("name", value)]` pairs. Named parameters that aren’t in the domain or the URI become the query string. You may leave out trailing optional parameters, and a `None` leaves out its parameter, but you can’t skip an optional segment in the middle. Each value is percent-encoded.

A route with a domain takes the URL’s host from its domain. Laravel never takes its domain parameters from the current request, so always pass them, and each must be a single host label. The scheme and port come from the current request, or from `APP_URL` outside a request.

``` rust
// http://localhost/users/1...
let user = laravel::url::route(users::show, 1)?;

// http://localhost/posts/1/comments/2...
let comment = laravel::url::route(comments::show, (1, 2))?;

// http://localhost/users?page=2...
let second_page = laravel::url::route(users::index, [("page", 2)])?;
```

Links follow a route when its URI changes, and renaming or removing the route’s handler is a compile error.

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` when the handler handles no route, or handles routes with different URIs or domains. It also fails when a required parameter is missing or empty, when an optional parameter has a value but an optional parameter before it doesn’t, or when there are more positional parameters than placeholders.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application [`Context`](../context/struct.Context.md "struct laravel::context::Context").
