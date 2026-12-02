> Laravel Rust 0.1.4 · `laravel::testing::TestRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#148)

[laravel](../index.md)::[testing](index.md)

# Struct TestRequest 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#148)

``` rust
pub struct TestRequest { /* private fields */ }
```

A request to send to the application, from [`MakesHttpRequests`](trait.MakesHttpRequests.md "trait laravel::testing::MakesHttpRequests").

Its methods add headers, cookies, a body, a session, or a user. Awaiting the request boots the application if needed, sends the request, and returns a [`TestResponse`](struct.TestResponse.md "struct laravel::testing::TestResponse").

``` rust
use laravel::testing::MakesHttpRequests;

app.post("/api/users")
    .header("accept-language", "fr")
    .json(serde_json::json!({ "name": "Abigail" }))
    .await
    .assert_created();
```

<a id="panics"></a>

## [§](#panics)Panics

Awaiting the request panics when the application fails to boot, or when a problem with its `#[laravel::auth::page]` handlers stops it from serving requests. It also panics in these cases:

- An [attached](#method.attach "method laravel::testing::TestRequest::attach") file can’t be read.
- The request attaches a file and also has a [`json`](#method.json "method laravel::testing::TestRequest::json") or raw [`body`](#method.body "method laravel::testing::TestRequest::body").
- [`follow_redirects`](#method.follow_redirects "method laravel::testing::TestRequest::follow_redirects") follows more than ten redirects.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestRequest"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#163)

### `impl TestRequest`

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#195)

#### `pub fn header(self, name: &str, value: impl AsRef<str>) -> Self`

Add a header, replacing any header with the same name.

The value may be any string type, such as `.header("x-team", format!("team-{id}"))`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the name or value isn’t a valid header.

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#218)

#### `pub fn token(self, token: impl AsRef<str>) -> Self`

Authenticate with a bearer token in the `Authorization` header, as an API client does.

``` rust
app.get("/api/user").token(&token).await.assert_ok();
```

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the token can’t be sent in a header.

<a id="method.cookie"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#235)

#### `pub fn cookie(self, name: &str, value: impl AsRef<str>) -> Self`

Send a cookie with a plain-text value.

The route reads the given value whether or not its middleware decrypts cookies, as the `web` group’s [`EncryptCookies`](../cookie/struct.EncryptCookies.md "struct laravel::cookie::EncryptCookies") does. The cookie replaces any cookie with the same name, including one from [`with_cookies_from`](#method.with_cookies_from "method laravel::testing::TestRequest::with_cookies_from").

``` rust
app.get("/").cookie("theme", "dark").await.assert_see("dark");
```

<a id="method.with_cookies_from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#263)

#### `pub fn with_cookies_from(self, response: &TestResponse) -> Self`

Send the cookies that a previous response set, as a browser would store them.

The request doesn’t send cookies that the response removed, such as with [`Response::without_cookie`](../http/struct.Response.md#method.without_cookie "method laravel::http::Response::without_cookie"). It also doesn’t send cookies that expired on the application’s clock after the response arrived.

When the previous request used [`follow_redirects`](#method.follow_redirects "method laravel::testing::TestRequest::follow_redirects"), this request sends the cookies that every response along the redirects set. When two responses set the same cookie, the later value wins. A [`cookie`](#method.cookie "method laravel::testing::TestRequest::cookie") with the same name takes precedence over both.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#293)

#### `pub fn json(self, body: impl Serialize) -> Self`

Send a JSON body, and ask for a JSON response.

This method sets both the `content-type` and `accept` headers to `application/json`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the body can’t be serialized as JSON.

<a id="method.form"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#313)

#### `pub fn form(self, body: impl Serialize) -> Self`

Send a form body as `application/x-www-form-urlencoded`.

When the request also [attaches](#method.attach "method laravel::testing::TestRequest::attach") a file, the fields go in the multipart form instead.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the body can’t be serialized as a form.

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#340)

#### `pub fn body(self, content: impl Into<Bytes>) -> Self`

Send a body exactly as given, such as a webhook’s payload or input that isn’t valid JSON.

Set the body’s `content-type` with [`header`](#method.header "method laravel::testing::TestRequest::header"). If you call more than one of `body`, [`json`](#method.json "method laravel::testing::TestRequest::json"), and [`form`](#method.form "method laravel::testing::TestRequest::form"), the last call sets the body. A request with a raw body can’t also [attach](#method.attach "method laravel::testing::TestRequest::attach") files.

``` rust
app.post("/webhooks/stripe")
    .header("content-type", "application/json")
    .body(r#"{"type": "invoice.paid"}"#)
    .await
    .assert_ok();
```

<a id="method.with_session"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#364)

#### `pub fn with_session(self, values: impl Serialize) -> Self`

Start the request’s session with these values, such as a user’s cart.

Keys may use dot notation, and calling this method again adds more values. The route must start a session, as the `web` middleware group does.

``` rust
app.get("/checkout")
    .with_session(serde_json::json!({ "cart": [1, 2] }))
    .await
    .assert_ok();
```

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the values aren’t a map, or can’t be serialized.

<a id="method.acting_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#384)

#### `pub fn acting_as<U: Authenticatable>(self, user: &U) -> Self`

Send the request as a logged-in user, for the guard that authenticates the user’s type.

The user isn’t stored in the session, and [`Authenticate::via`](../auth/struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via") doesn’t run its guard. Redirects that the request follows are sent as the same user, even after a handler logs the user out.

``` rust
app.get("/dashboard").acting_as(&user).await.assert_ok();
```

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#411)

#### `pub fn from(self, page: &str) -> Self`

Send the request from a page of the application, in the `Referer` header as a browser does.

[`Redirect::back`](../http/struct.Redirect.md#method.back "associated function laravel::http::Redirect::back") then returns to that page, and [`assert_redirect_back`](struct.TestResponse.md#method.assert_redirect_back "method laravel::testing::TestResponse::assert_redirect_back") can check the redirect. A path resolves against the request’s host.

``` rust
app.post("/profile")
    .from("/profile/edit")
    .form([("email", "not-an-email")])
    .await
    .assert_redirect_back_with_errors(&["email"]);
```

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the page isn’t a valid header value.

<a id="method.with_ip"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#442)

#### `pub fn with_ip(self, ip: impl Into<IpAddr>) -> Self`

Send the request from an IP address other than `127.0.0.1`.

Use a load balancer’s address to test [trusted proxies](../http/struct.MiddlewareConfig.md#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies"), or a client’s address to test `request.ip()`:

``` rust
app.get("/")
    .with_ip([10, 0, 0, 1])
    .header("x-forwarded-for", "203.0.113.7")
    .await
    .assert_ok();
```

<a id="method.attach"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#472)

#### `pub fn attach(self, name: &str, attachment: impl Into<Attachment>) -> Self`

Upload a file, as a form with a file input named `name` does.

The request sends the file as `multipart/form-data`, along with any [`form`](#method.form "method laravel::testing::TestRequest::form") fields. It can’t also have a [`json`](#method.json "method laravel::testing::TestRequest::json") or raw [`body`](#method.body "method laravel::testing::TestRequest::body"). Unless the [`Attachment`](../http/client/struct.Attachment.md "struct laravel::http::client::Attachment") sets a content type, the request guesses the type from the file name, as browsers do. A relative path resolves against the application’s base path.

``` rust
use laravel::http::client::Attachment;

app.post("/avatar")
    .attach("avatar", Attachment::from_data(png, "taylor.png"))
    .form(&[("name", "Taylor")])
    .await
    .assert_ok();

app.post("/avatar")
    .attach("avatar", Attachment::from_path("tests/fixtures/taylor.png"))
    .await
    .assert_ok();
```

<a id="method.follow_redirects"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#500)

#### `pub fn follow_redirects(self) -> Self`

Follow the response’s redirects, as a browser would, and return the response for the page they lead to, such as the page a form redirects to after it saves:

``` rust
app.post("/posts")
    .form([("title", "Hello")])
    .follow_redirects()
    .await
    .assert_ok()
    .assert_see("Post created!");
```

The request follows each redirect with a `GET`, or with the same method and body for a `307` or `308`. It sends the cookies that the responses set, so the session carries over. The request doesn’t follow a redirect to another scheme or host, and returns that redirect response instead.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Awaiting the request panics after ten redirects, which usually means a redirect loop.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TestRequest"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#146)

### `impl Clone for TestRequest`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#146)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TestRequest"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#146)

### `impl Debug for TestRequest`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#146)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-TestRequest"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#812)

### `impl IntoFuture for TestRequest`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#813)

#### `type Output = TestResponse`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#814)

#### `type IntoFuture = Pin<Box<dyn Future<Output = TestResponse> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#816)

#### `fn into_future(self) -> Self::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
