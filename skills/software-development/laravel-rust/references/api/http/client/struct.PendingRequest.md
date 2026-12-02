> Laravel Rust 0.1.4 · `laravel::http::client::PendingRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.PendingRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#40)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct PendingRequest 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#40)

``` rust
pub struct PendingRequest { /* private fields */ }
```

An outgoing request that is still being configured.

Await the request, or call [`send`](#method.send "method laravel::http::client::PendingRequest::send"), to send it. You may set its options in any order. A pending request without a URL is a template: call a verb on it, such as [`get`](#method.get "method laravel::http::client::PendingRequest::get"), to start each request from the same options.

Invalid options, such as a header name with a space, don’t panic. Instead, sending the request returns [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid").

The request’s `Debug` output leaves out values that may hold secrets. It omits the `Authorization`, `Proxy-Authorization`, and `Cookie` headers, the credentials and query strings of its URLs, and the values of its query and URL parameters.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#59)

### `impl PendingRequest`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#61)

#### `pub fn new() -> PendingRequest`

A `GET` request without a URL, to configure as a template.

<a id="method.method"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#83)

#### `pub fn method(&self) -> &Method`

The request’s method, for inspecting it in a [`Client::before_sending`](struct.Client.md#method.before_sending "method laravel::http::client::Client::before_sending") hook.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#104)

#### `pub fn url(&self) -> Result<Url, Error>`

The resolved URL, with the base URL, placeholders, and query parameters applied.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the request has no URL, when the URL isn’t an absolute `http` or `https` URL, or when its placeholders can’t be filled.

``` rust
use laravel::http::client;

let request = client::base_url("https://example.com/v1")
    .get("/users")
    .query([("page", 2)]);

assert_eq!(request.url()?.as_str(), "https://example.com/v1/users?page=2");
```

<a id="method.header_value"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#149)

#### `pub fn header_value(&self, name: &str) -> Option<&str>`

A configured header’s value, if the header is set and its value is text.

The client’s default headers and the headers that the body generates are added when the request is sent, so this method doesn’t see them.

<a id="method.header_map"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#155)

#### `pub fn header_map(&self) -> &HeaderMap`

The configured headers, without the client’s default headers or the headers that the body generates.

<a id="method.body_bytes"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#176)

#### `pub fn body_bytes(&self) -> Option<Bytes>`

The buffered body, for inspecting or signing a JSON, raw, or URL-encoded form body.

Returns empty bytes when the request has no body. Returns `None` for a file or multipart body, because those are streamed when the request is sent rather than buffered.

``` rust
use laravel::http::{Method, client};

let request = client::post("https://example.com/users")
    .header("x-version", "v2")
    .form([("name", "Taylor Otwell")]);

assert_eq!(request.method(), Method::POST);
assert_eq!(request.header_value("x-version"), Some("v2"));
assert_eq!(request.header_map()["x-version"], "v2");
assert_eq!(request.body_bytes().unwrap(), "name=Taylor+Otwell");
```

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#190)

#### `pub fn get(&self, url: impl Into<String>) -> PendingRequest`

Start a `GET` request to `url` with this request’s options.

<a id="method.head"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#195)

#### `pub fn head(&self, url: impl Into<String>) -> PendingRequest`

Start a `HEAD` request to `url` with this request’s options.

<a id="method.post"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#200)

#### `pub fn post(&self, url: impl Into<String>) -> PendingRequest`

Start a `POST` request to `url` with this request’s options.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#205)

#### `pub fn put(&self, url: impl Into<String>) -> PendingRequest`

Start a `PUT` request to `url` with this request’s options.

<a id="method.patch"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#210)

#### `pub fn patch(&self, url: impl Into<String>) -> PendingRequest`

Start a `PATCH` request to `url` with this request’s options.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#215)

#### `pub fn delete(&self, url: impl Into<String>) -> PendingRequest`

Start a `DELETE` request to `url` with this request’s options.

<a id="method.request"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#223)

#### `pub fn request(&self, method: Method, url: impl Into<String>) -> PendingRequest`

Start a request with any method to `url` with this request’s options.

The request uses a URL that starts with `http://` or `https://` as it is. Any other URL is relative to the [base URL](#method.base_url "method laravel::http::client::PendingRequest::base_url").

<a id="method.base_url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#235)

#### `pub fn base_url(self, url: impl Into<String>) -> PendingRequest`

Resolve relative URLs against `url`.

For example, with a base URL of `https://api.example.com/v1`, a request to `/users` goes to `https://api.example.com/v1/users`.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#249)

#### `pub fn header(self, name: &str, value: impl AsRef<str>) -> PendingRequest`

Add a header, replacing any with the same name.

``` rust
laravel::http::client::get("https://example.com")
    .header("x-tenant", "acme")
    .await?;
```

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#274)

#### `pub fn headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> PendingRequest`

where K: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, V: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

Add several headers, replacing any with the same names.

``` rust
laravel::http::client::get("https://example.com")
    .headers([("x-tenant", "acme"), ("x-request-id", "4f2a9c")])
    .await?;
```

<a id="method.accept"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#285)

#### `pub fn accept(self, content_type: impl AsRef<str>) -> PendingRequest`

Ask for a response of this content type, by setting the `Accept` header.

<a id="method.accept_json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#290)

#### `pub fn accept_json(self) -> PendingRequest`

Ask for a JSON response, by setting the `Accept` header to `application/json`.

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#295)

#### `pub fn token(self, token: impl AsRef<str>) -> PendingRequest`

Authenticate with a bearer token, which the request sends in the `Authorization` header.

<a id="method.basic_auth"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#300)

#### `pub fn basic_auth( self, username: impl AsRef<str>, password: impl AsRef<str>, ) -> PendingRequest`

Authenticate with HTTP basic authentication.

<a id="method.user_agent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#308)

#### `pub fn user_agent(self, user_agent: impl AsRef<str>) -> PendingRequest`

Send this `User-Agent` header instead of the [client’s](struct.Client.md#method.user_agent "method laravel::http::client::Client::user_agent").

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#338)

#### `pub fn query(self, query: impl Serialize) -> PendingRequest`

Add query parameters after any that the URL already has.

Pass pairs, a struct, or a map whose values are text, numbers, or booleans. The request leaves out `None` values. Each call adds to the earlier parameters, so you may pass pairs with different value types in separate calls. A list or an object nested inside a value fails the request with an [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid") that names the key.

``` rust
#[derive(serde::Serialize)]
struct Search {
    q: String,
    page: u32,
    sort: Option<String>,
}

laravel::http::client::get("https://example.com/users")
    .query([("name", "Taylor"), ("role", "admin")])
    .query([("page", 2)])
    .await?;

laravel::http::client::get("https://example.com/search")
    .query(Search { q: "rust".into(), page: 2, sort: None })
    .await?;
```

<a id="method.url_parameters"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#362)

#### `pub fn url_parameters(self, parameters: impl Serialize) -> PendingRequest`

Fill the URL’s `{name}` placeholders from pairs, a struct, or a map, as [`query`](#method.query "method laravel::http::client::PendingRequest::query") accepts.

The request encodes each value as one path segment, so a value such as `../admin` can’t change the path. A `{+name}` placeholder inserts its value as it is, such as a whole base URL. A placeholder without a value fails the request with [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid"), and so does a segment value that’s empty, `.`, or `..`.

``` rust
laravel::http::client::get("https://api.github.com/repos/{owner}/{repo}")
    .url_parameters([("owner", owner), ("repo", repo)])
    .await?;
```

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#375)

#### `pub fn json(self, body: impl Serialize) -> PendingRequest`

Send a JSON body, with a `Content-Type` of `application/json`.

A value that can’t be serialized as JSON fails the request with [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid").

<a id="method.form"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#389)

#### `pub fn form(self, body: impl Serialize) -> PendingRequest`

Send a form body, with a `Content-Type` of `application/x-www-form-urlencoded`.

Pass pairs, a struct, or a map, as [`query`](#method.query "method laravel::http::client::PendingRequest::query") accepts. When the request has [attachments](#method.attach "method laravel::http::client::PendingRequest::attach"), it sends the fields in a multipart form alongside the files.

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#406)

#### `pub fn body( self, body: impl Into<Bytes>, content_type: impl AsRef<str>, ) -> PendingRequest`

Send a raw body of the given content type.

``` rust
laravel::http::client::put("https://example.com/photo")
    .body(photo, "image/jpeg")
    .await?;
```

<a id="method.body_file"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#423)

#### `pub fn body_file( self, path: impl AsRef<Path>, content_type: impl AsRef<str>, ) -> PendingRequest`

Send a file’s contents as the raw body.

The request streams the file from disk as it’s sent, rather than reading it into memory first. A relative path resolves against the application’s base path.

``` rust
laravel::http::client::put("https://example.com/backups/latest")
    .body_file("storage/app/backup.zip", "application/zip")
    .await?;
```

<a id="method.attach"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#446)

#### `pub fn attach( self, name: &str, attachment: impl Into<Attachment>, ) -> PendingRequest`

Attach a file under a form field, and send the request as a multipart form.

The request sends any [`form`](#method.form "method laravel::http::client::PendingRequest::form") fields alongside the files. Pass an [`Attachment`](struct.Attachment.md "struct laravel::http::client::Attachment"), or a file that the application received. To attach several files, call this method once for each file. You may use the same field name more than once to send several files under it.

``` rust
use laravel::http::client::{self, Attachment};

client::post("https://example.com/photos")
    .attach("photo", Attachment::from_data(png, "taylor.png"))
    .attach("report", Attachment::from_path("storage/app/reports/q3.pdf"))
    .form([("caption", "At Laracon")])
    .await?;
```

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#466)

#### `pub fn timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> PendingRequest`

Wait this long for the whole response, including its body, such as `3.seconds()`.

This timeout replaces the [client’s](struct.Client.md#method.timeout "method laravel::http::client::Client::timeout"), which is 30 seconds by default. Zero means no limit.

``` rust
use laravel::time::ToSpan;

laravel::http::client::get("https://example.com").timeout(3.seconds()).await?;
```

<a id="method.total_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#490)

#### `pub fn total_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> PendingRequest`

Wait at most this long for the request and all its [retries](#method.retry "method laravel::http::client::PendingRequest::retry"), including the waits between them, such as `5.seconds()`.

Each attempt waits for the shorter of its [`timeout`](#method.timeout "method laravel::http::client::PendingRequest::timeout") and the time left. The request stops retrying when the next wait wouldn’t end in time. Zero, the default, means no limit.

``` rust
use laravel::http::client::{self, Backoff};
use laravel::time::ToSpan;

client::get("https://example.com")
    .timeout(2.seconds())
    .retry(5, Backoff::exponential(200.milliseconds()))
    .total_timeout(5.seconds())
    .await?;
```

<a id="method.configure_transport"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#515)

#### `pub fn configure_transport( self, configure: impl Fn(ClientBuilder) -> ClientBuilder + Send + Sync + 'static, ) -> PendingRequest`

Configure a transport for this request only.

The callback runs after the client’s own [`configure_transport`](struct.Client.md#method.configure_transport "method laravel::http::client::Client::configure_transport") callbacks, and it doesn’t change the client or the request’s other options. Retries reuse the same transport, but each separate request builds its own. A request that a fake answers on every attempt doesn’t build a transport.

``` rust
use laravel::http::client;

use client::reqwest::redirect::Policy;

let response = client::get("https://example.com")
    .token("secret")
    .configure_transport(|transport| transport.redirect(Policy::none()))
    .await?;
```

<a id="method.retry"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#549)

#### `pub fn retry(self, times: u32, backoff: impl Into<Backoff>) -> PendingRequest`

Make up to `times` attempts, waiting `backoff` between them, while the request fails to connect or gets a status outside `2xx`.

When every attempt fails, sending returns the last attempt’s [`Error`](enum.Error.md "enum laravel::http::client::Error"), as though the request called [`ensure_successful`](#method.ensure_successful "method laravel::http::client::PendingRequest::ensure_successful"). A `times` of zero makes one attempt. The request never retries when it’s invalid, or when a fake [prevents stray requests](struct.HttpFake.md#method.prevent_stray_requests "method laravel::http::client::HttpFake::prevent_stray_requests") and no pattern matches.

A `429` or `503` response may send a `Retry-After` header, in seconds or as an HTTP date. The header sets the shortest wait before the next attempt. If the header asks for longer than the request’s [`timeout`](#method.timeout "method laravel::http::client::PendingRequest::timeout"), or for longer than the backoff when the request has no timeout, sending returns that response’s error without waiting. With a [`total_timeout`](#method.total_timeout "method laravel::http::client::PendingRequest::total_timeout"), the request instead stops retrying when the next wait wouldn’t end before the total timeout.

``` rust
use laravel::http::client::{self, Backoff};
use laravel::time::ToSpan;

client::get("https://example.com").retry(3, 100.milliseconds()).await?;
client::get("https://example.com")
    .retry(5, Backoff::exponential(100.milliseconds()))
    .await?;
```

<a id="method.retry_when"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#572)

#### `pub fn retry_when( self, when: impl Fn(&Error, u32) -> bool + Send + Sync + 'static, ) -> PendingRequest`

Retry only when the callback returns `true`.

The callback receives the failed attempt’s error and the attempt’s number, starting at 1.

``` rust
use laravel::http::client::{self, Error};
use laravel::time::ToSpan;

client::get("https://example.com")
    .retry(3, 100.milliseconds())
    .retry_when(|error, _attempt| matches!(error, Error::Connection(_)))
    .await?;
```

<a id="method.ensure_successful"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#578)

#### `pub fn ensure_successful(self) -> PendingRequest`

Return an [`Error::Status`](enum.Error.md#variant.Status "variant laravel::http::client::Error::Status") for a response outside `2xx`, rather than the response.

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#599)

#### `pub fn send( self, ) -> impl Future<Output = Result<Response, Error>> + Send + 'static`

Send the request and return its response.

The request uses the [`Client`](struct.Client.md "struct laravel::http::client::Client") that started it, or the application’s client when a module helper started it. Awaiting the request does the same.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the request is invalid or gets no response, after any retries. With [`ensure_successful`](#method.ensure_successful "method laravel::http::client::PendingRequest::ensure_successful") or [`retry`](#method.retry "method laravel::http::client::PendingRequest::retry"), it also fails for a response outside `2xx`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context. Also panics when a module helper started the request and the application’s [`Client`](struct.Client.md "struct laravel::http::client::Client") isn’t registered as an instance.

<a id="method.stream"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#627)

#### `pub fn stream( self, ) -> impl Future<Output = Result<StreamedResponse, Error>> + Send + 'static`

Send the request, and return a [`StreamedResponse`](struct.StreamedResponse.md "struct laravel::http::client::StreamedResponse") as soon as the response begins, so you can read its body as it arrives.

Use this method for large downloads, and for APIs that send their answer in parts, such as server-sent events. Retries, [`ensure_successful`](#method.ensure_successful "method laravel::http::client::PendingRequest::ensure_successful"), and fakes work as they do for [`send`](#method.send "method laravel::http::client::PendingRequest::send"). When the request doesn’t enforce a successful status, the body stays unread for every status.

For a status error, the request reads up to 8 KiB of the body to explain the failure. If that read fails or times out, the error keeps the status, the headers, and the part of the body read so far.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails as [`send`](#method.send "method laravel::http::client::PendingRequest::send") does, before the body reaches the caller. A status error may hold only the start of the body rather than the whole body.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context. Also panics when a module helper started the request and the application’s [`Client`](struct.Client.md "struct laravel::http::client::Client") isn’t registered as an instance.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PendingRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#38)

### `impl Clone for PendingRequest`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#38)

#### `fn clone(&self) -> PendingRequest`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PendingRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#696)

### `impl Debug for PendingRequest`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#697)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-PendingRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#680)

### `impl Default for PendingRequest`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#681)

#### `fn default() -> PendingRequest`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoFuture-for-PendingRequest"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#686)

### `impl IntoFuture for PendingRequest`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#687)

#### `type Output = Result<Response, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#688)

#### `type IntoFuture = Pin<Box<dyn Future<Output = <PendingRequest as IntoFuture>::Output> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/pending.rs#691)

#### `fn into_future(self) -> <PendingRequest as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
