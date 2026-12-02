> Laravel Rust 0.1.4 · `laravel::url` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/url.rs#1)

[laravel](../index.md)

# Module url 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/url.rs#1)

Generate URLs to routes, to paths, and to package assets.

[`route`](fn.route.md "fn laravel::url::route") finds a route by its handler and fills in its parameters. [`to`](fn.to.md "fn laravel::url::to") builds a URL to a path, and [`vendor_asset`](fn.vendor_asset.md "fn laravel::url::vendor_asset") builds one to a file a package published. A signed URL carries a signature, so the application can tell whether someone changed its parameters.

``` rust
use laravel::time::ToSpan;

laravel::url::route(show, 1)?; // http://localhost/users/1...
laravel::url::to("/about"); // http://localhost/about...
laravel::url::signed_route(unsubscribe, 1)?;
laravel::url::temporary_signed_route(unsubscribe, 1.day(), 1)?;
laravel::url::vendor_asset("billing", "app.css");
```

To learn more, check out the [URL generation guide](../../manual/urls.md).

<a id="macros"></a>

## Macros

[route](macro.route.md)  
Build the absolute URL of a route from its handler and optional parameters.

<a id="enums"></a>

## Enums

[InvalidSignature](enum.InvalidSignature.md)  
Why a request’s signature isn’t valid. Both variants respond with `403 Forbidden`.

<a id="traits"></a>

## Traits

[RouteParam](trait.RouteParam.md)  
A value that can fill a route parameter.

[RouteParams](trait.RouteParams.md)  
Values for a route’s parameters: `()`, a single [`RouteParam`](trait.RouteParam.md "trait laravel::url::RouteParam"), a tuple of two to four parameters in order, or an array or vector of `(name, value)` pairs.

<a id="functions"></a>

## Functions

[route](fn.route.md)  
The absolute URL of the route a handler handles.

[signed_route](fn.signed_route.md)  
The signed absolute URL of the route a handler handles. Laravel builds the URL as [`url::route`](fn.route.md "fn laravel::url::route") does, and adds a `signature` query parameter.

[temporary_signed_route](fn.temporary_signed_route.md)  
A signed URL, as [`signed_route`](fn.signed_route.md "fn laravel::url::signed_route") builds it, that stops working at `expiration`. The expiration is either a length of time from now, such as `30.minutes()`, or the [`Moment`](../time/struct.Moment.md "struct laravel::time::Moment") the URL expires at.

[to](fn.to.md)  
The absolute URL of a path. For example, `to("/about")` returns `http://localhost/about`.

[vendor_asset](fn.vendor_asset.md)  
The URL of a package’s asset that was registered with [`Routing::assets`](../routing/struct.Routing.md#method.assets "method laravel::routing::Routing::assets"). For example, `vendor_asset("inspire", "inspire.css")` returns `http://localhost/vendor/inspire/inspire.css?id=3f9a…`.
