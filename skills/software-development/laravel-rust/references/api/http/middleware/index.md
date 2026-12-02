> Laravel Rust 0.1.4 · `laravel::http::middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware.rs#1)

[laravel](../../index.md)::[http](../index.md)

# Module middleware 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware.rs#1)

The framework’s own middleware, for the checks most applications need on every request.

This module holds the defaults that [`MiddlewareConfig`](../struct.MiddlewareConfig.md "struct laravel::http::MiddlewareConfig") installs, such as [`TrustHosts`](struct.TrustHosts.md "struct laravel::http::middleware::TrustHosts"), [`TrimStrings`](struct.TrimStrings.md "struct laravel::http::middleware::TrimStrings"), and [`PreventRequestForgery`](struct.PreventRequestForgery.md "struct laravel::http::middleware::PreventRequestForgery"). It also holds middleware you attach yourself, such as [`Throttle`](struct.Throttle.md "struct laravel::http::middleware::Throttle"), [`ValidateSignature`](struct.ValidateSignature.md "struct laravel::http::middleware::ValidateSignature"), and [`CacheHeaders`](struct.CacheHeaders.md "struct laravel::http::middleware::CacheHeaders"), and the limits [`LimitBody`](struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), [`LimitUploads`](struct.LimitUploads.md "struct laravel::http::middleware::LimitUploads"), and [`Timeout`](struct.Timeout.md "struct laravel::http::middleware::Timeout"). To write your own middleware, use the [`Middleware`](../trait.Middleware.md "trait laravel::http::Middleware") trait or the [`#[middleware]`](../attr.middleware.md "attr laravel::http::middleware") attribute in [`laravel::http`](../index.md "mod laravel::http"). To learn more, check out the [middleware guide](../../../manual/middleware.md).

<a id="structs"></a>

## Structs

[CacheHeaders](struct.CacheHeaders.md)  
Sets `Cache-Control` on the responses of the routes it’s attached to. With [`etag`](struct.CacheHeaders.md#method.etag "method laravel::http::middleware::CacheHeaders::etag"), it also tags responses so browsers and CDNs can revalidate them with a `304 Not Modified`.

[ConvertEmptyStringsToNull](struct.ConvertEmptyStringsToNull.md)  
Turns empty string input into `null`, except the fields you name.

[HandleCors](struct.HandleCors.md)  
Adds CORS headers to the responses for the paths in the `cors` [config section](../../config/cors/struct.Cors.md "struct laravel::config::cors::Cors"), which are `api/*` by default, and answers their preflight requests. It leaves other paths alone.

[InvalidProxy](struct.InvalidProxy.md)  
The error returned when a proxy given to [`MiddlewareConfig::try_trust_proxies`](../struct.MiddlewareConfig.md#method.try_trust_proxies "method laravel::http::MiddlewareConfig::try_trust_proxies") isn’t an IP address, a network such as `10.0.0.0/8`, or `*`.

[LimitBody](struct.LimitBody.md)  
The largest request body, in bytes, that Laravel reads into memory. The limit applies to JSON, URL-encoded forms, and raw bodies.

[LimitUploads](struct.LimitUploads.md)  
The largest multipart form, in bytes, including the files that stream to disk.

[PreventRequestForgery](struct.PreventRequestForgery.md)  
Rejects cross-site requests that change state, with a `419` response.

[PreventStaleDatabaseReads](struct.PreventStaleDatabaseReads.md)  
Send reads on the default database connection to its writer after a write in the same session.

[SecurityHeaders](struct.SecurityHeaders.md)  
Adds two security headers to every response:

[SpoofMethods](struct.SpoofMethods.md)  
Lets HTML forms send `PUT`, `PATCH`, and `DELETE` requests through a hidden `_method` field, even though a form can only send `GET` and `POST`:

[Throttle](struct.Throttle.md)  
Limits how many requests each client may make, such as 60 a minute.

[TimedOut](struct.TimedOut.md)  
The error that Laravel reports when a request takes longer than its [`Timeout`](struct.Timeout.md "struct laravel::http::middleware::Timeout").

[Timeout](struct.Timeout.md)  
How long a route’s handler may take to return its response.

[TrimStrings](struct.TrimStrings.md)  
Trims leading and trailing whitespace and NUL bytes from string input, except passwords and the fields you name. Validation skips most rules on a string of only those characters, as Laravel does, so trimming them keeps such a string from reaching a handler unchecked.

[TrustHosts](struct.TrustHosts.md)  
Rejects requests for hosts that the application isn’t served at, with a `400 Bad Request`.

[ValidateSignature](struct.ValidateSignature.md)  
Rejects requests whose URL isn’t [signed](../../url/fn.signed_route.md "fn laravel::url::signed_route"), or whose signature has expired, with a `403 Forbidden`.

[ValidateSignatureIgnoring](struct.ValidateSignatureIgnoring.md)  
Validates signed URLs while ignoring specific query parameters. See [`ValidateSignature::ignore`](struct.ValidateSignature.md#method.ignore "associated function laravel::http::middleware::ValidateSignature::ignore").
