> Laravel Rust 0.1.4 · `laravel::http::client::Client` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.Client.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#63)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct Client 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#63)

``` rust
pub struct Client { /* private fields */ }
```

An HTTP client, which holds the defaults that outgoing requests start from, the hooks that see each request, and the connections the requests share.

The module helpers, such as [`client::get`](fn.get.md "fn laravel::http::client::get"), use the application’s client. You may also construct a client and start requests with its [`get`](#method.get "method laravel::http::client::Client::get") and other methods. A client you construct has its own settings and hooks, but it uses the current application’s fakes and file paths. Clones of a client share connections until their transport settings change.

| Setting                                                                                              | Default                                     |
|------------------------------------------------------------------------------------------------------|---------------------------------------------|
| [`timeout`](#method.timeout "method laravel::http::client::Client::timeout")                         | 30 seconds                                  |
| [`connect_timeout`](#method.connect_timeout "method laravel::http::client::Client::connect_timeout") | 10 seconds                                  |
| [`user_agent`](#method.user_agent "method laravel::http::client::Client::user_agent")                | `Laravel-Rust/` and the framework’s version |

Laravel registers a client with these defaults. To change them, register your own client as an instance. Because requests read an instance without building it first, requests also work inside other services’ factories:

``` rust
use laravel::Application;
use laravel::config::Env;
use laravel::http::client::Client;
use laravel::time::ToSpan;

let app = Application::configure()
    .replace_env(Env::default())
    .with_services(|app| {
        app.instance(
            Client::new()
                .timeout(10.seconds())
                .user_agent("Acme/1.0")
                .before_sending(|request| request.header("x-tenant", "acme"))
                .after_response(|response| tracing::debug!(status = %response.status())),
        );
    })
    .create();
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Client"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#73)

### `impl Client`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#75)

#### `pub fn new() -> Client`

A client with the default settings.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#113)

#### `pub fn get(&self, url: impl Into<String>) -> PendingRequest`

Start a `GET` request using this client’s settings, hooks, and shared connections.

The request still uses the current application’s fakes and file paths.

``` rust
use laravel::http::client::Client;

let client = Client::new().user_agent("Acme/1.0");
let response = client.get("https://example.com/users").await?;
```

<a id="method.head"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#118)

#### `pub fn head(&self, url: impl Into<String>) -> PendingRequest`

Start a `HEAD` request using this client.

<a id="method.post"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#123)

#### `pub fn post(&self, url: impl Into<String>) -> PendingRequest`

Start a `POST` request using this client.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#128)

#### `pub fn put(&self, url: impl Into<String>) -> PendingRequest`

Start a `PUT` request using this client.

<a id="method.patch"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#133)

#### `pub fn patch(&self, url: impl Into<String>) -> PendingRequest`

Start a `PATCH` request using this client.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#138)

#### `pub fn delete(&self, url: impl Into<String>) -> PendingRequest`

Start a `DELETE` request using this client.

<a id="method.request"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#147)

#### `pub fn request(&self, method: Method, url: impl Into<String>) -> PendingRequest`

Start a request with any method using this client.

The request holds a shared handle to the client, so it can outlive this value. Clones of a client share its connection pool, and changing the transport settings on one clone gives that clone a new pool.

<a id="method.base_url"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#166)

#### `pub fn base_url(&self, url: impl Into<String>) -> PendingRequest`

Start a reusable request template using this client and base URL.

``` rust
use laravel::http::client::Client;

let api = Client::new().base_url("https://api.example.com").token("secret");
let response = api.get("/users").await?;
```

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#179)

#### `pub fn timeout(self, timeout: impl Into<ZonedDateTimeArithmetic>) -> Client`

Wait this long for each response, including its body, such as `10.seconds()`.

A request’s own [`timeout`](struct.PendingRequest.md#method.timeout "method laravel::http::client::PendingRequest::timeout") replaces this one. Zero means no limit.

<a id="method.connect_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#186)

#### `pub fn connect_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> Client`

Wait this long to connect to a server. Zero means no limit.

<a id="method.configure_transport"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#210)

#### `pub fn configure_transport( self, configure: impl Fn(ClientBuilder) -> ClientBuilder + Send + Sync + 'static, ) -> Client`

Configure the underlying reqwest transport, such as its certificates, proxy, or redirect policy.

The callbacks run in order when the client builds the transport, after it sets the connect timeout. Several first requests sent at once may run the callbacks at the same time, so keep them free of side effects. Request timeouts, hooks, retries, and fakes still apply.

Set response deadlines with [`timeout`](#method.timeout "method laravel::http::client::Client::timeout") rather than on the transport. A timeout set on the transport also limits streamed responses, even when the client’s timeout is zero.

``` rust
use laravel::http::client::{Client, reqwest};

let client = Client::new()
    .configure_transport(|transport| transport.redirect(reqwest::redirect::Policy::none()));
```

<a id="method.user_agent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#224)

#### `pub fn user_agent(self, user_agent: &str) -> Client`

Send this `User-Agent` header with requests that don’t set their own.

A value that isn’t a valid header value fails each request the client sends with [`Error::Invalid`](enum.Error.md#variant.Invalid "variant laravel::http::client::Error::Invalid").

<a id="method.before_sending"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#251)

#### `pub fn before_sending( self, hook: impl Fn(PendingRequest) -> PendingRequest + Send + Sync + 'static, ) -> Client`

Change every request before it’s sent, such as to add a header.

The hooks run once for each request, in the order you added them, before the client adds its default headers and the body’s headers. To limit a hook to one API or to sign the buffered body, inspect the request’s [`url`](struct.PendingRequest.md#method.url "method laravel::http::client::PendingRequest::url"), [`method`](struct.PendingRequest.md#method.method "method laravel::http::client::PendingRequest::method"), [`header_value`](struct.PendingRequest.md#method.header_value "method laravel::http::client::PendingRequest::header_value"), or [`body_bytes`](struct.PendingRequest.md#method.body_bytes "method laravel::http::client::PendingRequest::body_bytes"). Later hooks can still change the request, so add a signing hook last.

``` rust
use laravel::http::client::Client;

let client = Client::new().before_sending(|request| {
    if request.url().is_ok_and(|url| url.host_str() == Some("api.example.com")) {
        request.token("secret")
    } else {
        request
    }
});
```

<a id="method.after_response"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#263)

#### `pub fn after_response( self, hook: impl Fn(&Response) + Send + Sync + 'static, ) -> Client`

Run a hook on every response, such as to record metrics.

The hook sees the response to each attempt, including retried and faked attempts. It sees a [streamed](struct.PendingRequest.md#method.stream "method laravel::http::client::PendingRequest::stream") response from the network as soon as the response begins, without its body. If the response’s status fails the request, the hook sees the start of the body that the request read to explain the failure.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Client"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#62)

### `impl Clone for Client`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#62)

#### `fn clone(&self) -> Client`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Client"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#361)

### `impl Debug for Client`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#362)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Client"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#355)

### `impl Default for Client`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/service.rs#356)

#### `fn default() -> Client`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
