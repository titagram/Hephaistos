> Laravel Rust 0.1.4 · `laravel::cookie` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cookie/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/cookie.rs#1)

[laravel](../index.md)

# Module cookie 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/cookie.rs#1)

Cookies, for small values the browser keeps between requests, such as a theme or a dismissed banner.

Read cookies with [`Request::cookie`](../http/struct.Request.md#method.cookie "method laravel::http::Request::cookie"), and send them with [`Response::with_cookie`](../http/struct.Response.md#method.with_cookie "method laravel::http::Response::with_cookie"), as a `("name", "value")` pair or a [`Cookie`](struct.Cookie.md "struct laravel::cookie::Cookie") with attributes. On routes in the `web` group, [`EncryptCookies`](struct.EncryptCookies.md "struct laravel::cookie::EncryptCookies") encrypts every cookie you send and decrypts the cookies the browser sends back. To learn more, check out the [cookies guide](../../manual/cookies.md).

``` rust
use laravel::http::{Request, Response};
use laravel::cookie::Cookie;
use laravel::time::ToSpan;

async fn toggle_theme(request: Request) -> Response {
    let theme = match request.cookie("theme").as_deref() {
        Some("dark") => "light",
        _ => "dark",
    };

    Response::new(theme)
        .with_cookie(("theme", theme))
        .with_cookie(Cookie::new("remember", "1").max_age(30.days()))
        .without_cookie("tour")
}
```

<a id="structs"></a>

## Structs

[Cookie](struct.Cookie.md)  
A cookie with attributes, which you send with [`Response::with_cookie`](../http/struct.Response.md#method.with_cookie):

[EncryptCookies](struct.EncryptCookies.md)  
Encrypts the cookies on outgoing responses and decrypts the cookies the browser sends back, except the cookies you name. `EncryptCookies` is the first middleware in the `web` group.

[Removal](struct.Removal.md)  
The cookie that [`without_cookie`](../http/struct.Response.md#method.without_cookie) removes.

<a id="enums"></a>

## Enums

[SameSite](enum.SameSite.md)  
The `SameSite` attribute of a cookie.
