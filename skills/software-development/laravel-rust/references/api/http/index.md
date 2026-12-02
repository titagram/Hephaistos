> Laravel Rust 0.1.4 · `laravel::http` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http.rs#1)

[laravel](../index.md)

# Module http 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http.rs#1)

Requests, responses, and middleware for the routes your application serves, and the [`client`](client/index.md "mod laravel::http::client") for the requests it sends.

A handler takes a [`Request`](struct.Request.md "struct laravel::http::Request") or extractors such as [`Json`](struct.Json.md "struct laravel::http::Json"). It returns anything that implements [`IntoResponse`](trait.IntoResponse.md "trait laravel::http::IntoResponse"), such as a string, [`Json`](struct.Json.md "struct laravel::http::Json"), a [`Redirect`](struct.Redirect.md "struct laravel::http::Redirect"), a [`Download`](struct.Download.md "struct laravel::http::Download"), a [`Streamed`](struct.Streamed.md "struct laravel::http::Streamed") body, or a [`Response`](struct.Response.md "struct laravel::http::Response") you build. [`Middleware`](trait.Middleware.md "trait laravel::http::Middleware") runs around handlers, and [`MiddlewareConfig`](struct.MiddlewareConfig.md "struct laravel::http::MiddlewareConfig") holds the application’s global middleware and route groups.

``` rust
use laravel::http::{Json, Request};
use serde_json::{Value, json};

pub async fn show(request: Request) -> Json<Value> {
    Json(json!({ "path": request.path() }))
}
```

To learn more, check out the [requests](../../manual/requests.md), [responses](../../manual/responses.md), and [middleware](../../manual/middleware.md) guides.

<a id="modules"></a>

## Modules

[client](client/index.md)  
Outgoing HTTP requests, for when your application calls another service’s API, such as GitHub’s or a payment provider’s, and fakes of those requests for tests.

[header](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/index.html)  
HTTP header types

[middleware](middleware/index.md)  
The framework’s own middleware, for the checks most applications need on every request.

[sse](sse/index.md)  
Server-sent events, for pushing updates to a page as they happen, such as tasks added by other users or a job’s progress.

<a id="macros"></a>

## Macros

[redirect](macro.redirect.md)  
Build a [`Redirect`](struct.Redirect.md "struct laravel::http::Redirect") to a route from its handler and optional parameters.

<a id="structs"></a>

## Structs

[ClientGone](struct.ClientGone.md)  
The error that [`Sender::send`](struct.Sender.md#method.send "method laravel::http::Sender::send") returns once the client of a streamed response disconnects.

[Created](struct.Created.md)  
A `201 Created` response with a JSON body, usually the resource a handler just stored.

[Download](struct.Download.md)  
A download of content that the application generates, such as an export, a PDF, or a zip of a user’s files. The content type comes from the download’s file name unless you set one with [`content_type`](struct.Download.md#method.content_type "method laravel::http::Download::content_type").

[File](struct.File.md)  
A file on disk, sent as a response. The content type comes from the file’s extension. `File` answers conditional and range requests, so browsers can cache the file and resume downloads.

[HeaderMap](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderMap.html)  
A specialized [multimap](https://en.wikipedia.org/wiki/Multimap) for header names and values.

[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)  
Represents an HTTP header field value.

[Json](struct.Json.md)  
A JSON request body deserialized into `T`, or a JSON response serialized from `T`.

[JsonStream](struct.JsonStream.md)  
A JSON array sent as its items are made, such as the rows of a large query, so the items never have to be in memory all at once.

[Layer](struct.Layer.md)  
A tower layer used as middleware. You create one with [`layer`](fn.layer.md "fn laravel::http::layer").

[Method](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Method.html)  
The Request Method (VERB)

[MiddlewareConfig](struct.MiddlewareConfig.md)  
The application’s middleware. The global middleware runs on every request before routing, and the `web` and `api` groups run on the routes in `src/routes/web.rs` and `src/routes/api.rs`.

[MiddlewareGroup](struct.MiddlewareGroup.md)  
An ordered list of middleware. The first middleware runs first and wraps the rest.

[Next](struct.Next.md)  
The rest of the middleware stack and the route’s handler, passed to [`Middleware::handle`](trait.Middleware.md#tymethod.handle "method laravel::http::Middleware::handle").

[NoContent](struct.NoContent.md)  
A `204 No Content` response, with no body, usually after a handler deletes or updates a resource.

[PendingStore](struct.PendingStore.md)  
An upload waiting to be copied to a storage disk, from [`UploadedFile::store`](struct.UploadedFile.md#method.store "method laravel::http::UploadedFile::store") or [`UploadedFile::store_as`](struct.UploadedFile.md#method.store_as "method laravel::http::UploadedFile::store_as"). Awaiting it copies the file and returns its path on the disk.

[Query](struct.Query.md)  
Request query string parameters parsed into `T`.

[Redirect](struct.Redirect.md)  
A redirect, with a `302 Found` status by default.

[Request](struct.Request.md)  
An incoming request: its URL, headers, cookies, input, uploaded files, session, and route.

[RequestId](struct.RequestId.md)  
The ID of a request. Every log line written while handling the request carries the ID, and the response returns it in the `X-Request-Id` header. A user who reports a failed request can give you the ID, and you can use it to find the request’s logs.

[Response](struct.Response.md)  
An HTTP response. Anything a handler returns becomes one, and middleware get one from `next.run(request)`.

[Sender](struct.Sender.md)  
Sends a [`Streamed::channel`](struct.Streamed.md#method.channel "associated function laravel::http::Streamed::channel") response’s chunks.

[StatusCode](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html)  
An HTTP status code (`status-code` in RFC 9110 et al.).

[Streamed](struct.Streamed.md)  
A response sent chunk by chunk as it’s made, such as an AI model’s answer as it arrives. It works with the `useStream` hooks in `@laravel/stream-react` and `@laravel/stream-vue`.

[UploadedFile](struct.UploadedFile.md)  
A file uploaded with a `multipart/form-data` form. You get one as a field of a [validated struct](../validation/index.md "mod laravel::validation"), with the file’s validation rules on that field.

<a id="traits"></a>

## Traits

[IntoMiddleware](trait.IntoMiddleware.md)  
A value you can attach as middleware: a [`Middleware`](trait.Middleware.md "trait laravel::http::Middleware"), a [`MiddlewareGroup`](struct.MiddlewareGroup.md "struct laravel::http::MiddlewareGroup"), a tower layer wrapped with [`layer`](fn.layer.md "fn laravel::http::layer"), a limit such as [`LimitBody`](middleware/struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), or a tuple of up to six of these. A tuple’s middleware run in order.

[IntoResponse](trait.IntoResponse.md)  
A value that a handler can return, such as a string, `Json`, a tuple with a status code or headers, a view, a redirect, or a `laravel::Result` of any of these. `into_response` turns the value into a [`Response`](struct.Response.md "struct laravel::http::Response"), and the cookie and header methods turn it into a `Response` as they add to it.

[IntoStatusCode](trait.IntoStatusCode.md)  
A status code given as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), so `abort(404)` and `abort(StatusCode::NOT_FOUND)` both work.

[Middleware](trait.Middleware.md)  
Code that runs around a request’s handler, written as a type.

[QueryInput](trait.QueryInput.md)  
A struct that can be read from a request’s query string with [`Query`](struct.Query.md "struct laravel::prelude::Query") or [`Request::query`](struct.Request.md#method.query "method laravel::http::Request::query").

<a id="functions"></a>

## Functions

[layer](fn.layer.md)  
Use a tower layer, such as `tower_http::compression::CompressionLayer`, as middleware.

<a id="attributes"></a>

## Attribute Macros

[middleware](attr.middleware.md)
