> Laravel Rust 0.1.4 · `laravel::url::temporary_signed_route` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/fn.temporary_signed_route.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#80)

[laravel](../index.md)::[url](index.md)

# Function temporary_signed_route 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/signed.rs#80)

``` rust
pub fn temporary_signed_route<H, T>(
    handler: H,
    expiration: impl Into<Moment>,
    parameters: impl RouteParams,
) -> Result<String, Error>where
    H: RouteHandler<T>,
```

A signed URL, as [`signed_route`](fn.signed_route.md "fn laravel::url::signed_route") builds it, that stops working at `expiration`. The expiration is either a length of time from now, such as `30.minutes()`, or the [`Moment`](../time/struct.Moment.md "struct laravel::time::Moment") the URL expires at.

The URL carries the expiration in an `expires` query parameter that the signature covers.

``` rust
use laravel::time::ToSpan;

let url = laravel::url::temporary_signed_route(invoices::download, 30.minutes(), 1)?;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails as [`signed_route`](fn.signed_route.md "fn laravel::url::signed_route") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application [`Context`](../context/struct.Context.md "struct laravel::context::Context").
