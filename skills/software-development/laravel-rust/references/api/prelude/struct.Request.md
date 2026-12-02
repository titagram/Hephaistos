> Laravel Rust 0.1.4 · `laravel::prelude::Request` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Request.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#63)

[laravel](../index.md)::[prelude](index.md)

# Struct Request 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#63)

``` rust
pub struct Request { /* private fields */ }
```

An incoming request: its URL, headers, cookies, input, uploaded files, session, and route.

As a handler argument, `Request` reads the body before the handler runs, so the body input is ready right away. Because it reads the body, `Request` must be the handler’s last argument. Reading the body fails as [`load_input`](../http/struct.Request.md#method.load_input "method laravel::http::Request::load_input") does, and the error becomes the response.

You read body input as a type with [`validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate"), [`parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse"), or [`json`](../http/struct.Request.md#method.json "method laravel::http::Request::json"), and read query string parameters with [`query`](../http/struct.Request.md#method.query "method laravel::http::Request::query"), so a handler sees only the input the type describes and query parameters never bleed into form or JSON bodies. Uploaded files arrive as `UploadedFile` fields of a validated type:

``` rust
#[laravel::input]
struct Signup {
    name: Option<String>,
    #[serde(default)]
    subscribe: bool,
}

async fn store(request: laravel::http::Request) -> laravel::Result<String> {
    let signup: Signup = request.parse()?;
    let name = signup.name.as_deref().unwrap_or("stranger");

    Ok(format!("Hello, {name}! Subscribed: {}", signup.subscribe))
}
```

Middleware receive a `Request` too. In middleware, the body input is empty until something reads the body with [`load_input`](../http/struct.Request.md#method.load_input "method laravel::http::Request::load_input"). Later middleware and the handler see the input as each middleware leaves it.

To change the input whenever it’s read, without reading the body yourself, use [`transform_input`](../http/struct.Request.md#method.transform_input "method laravel::http::Request::transform_input"), as [`TrimStrings`](../http/middleware/struct.TrimStrings.md "struct laravel::http::middleware::TrimStrings") does.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/request.rs#5)

### `impl Request`

<a id="method.user"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/request.rs#27)

#### `pub async fn user<U>(&self) -> Result<Option<U>, Error>`

where U: [Authenticatable](../auth/trait.Authenticatable.md),

The logged-in user, or `None` for a guest. This is the user that [`Auth`](../auth/struct.Auth.md "struct laravel::auth::Auth") returns. The request loads the user once, so you get the same user here, through `Auth`, and through [`Authenticated`](../auth/struct.Authenticated.md "struct laravel::auth::Authenticated"):

``` rust
let user: Option<User> = request.user().await?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails as [`Auth::user`](../auth/struct.Auth.md#method.user "method laravel::auth::Auth::user") does, or when no guard authenticates `U`.

<a id="method.authenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/request.rs#46)

#### `pub async fn authenticated(&self) -> Result<bool, Error>`

Whether a user is logged in, either through a [request guard](../auth/trait.RequestGuard.md "trait laravel::auth::RequestGuard") or through the session guard. Unlike [`user`](../http/struct.Request.md#method.user "method laravel::http::Request::user"), `authenticated` doesn’t need the user’s type.

``` rust
if request.authenticated().await? {
    // ...
}
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the session guard can’t load the user, such as when its provider’s query fails.

<a id="method.can"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/request.rs#68)

#### `pub async fn can<U, Args, M>( &self, ability: impl Ability<U, Args, M>, args: Args, ) -> Result<bool, Error>`

where U: [Authenticatable](../auth/trait.Authenticatable.md), Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Whether the policy method allows the request’s user to perform the action, checked the way [`Authorizable::can`](../auth/trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") checks it. A guest is denied unless the method takes an `Option<&User>`.

``` rust
let allowed = request.can(PostPolicy::create, ()).await?;
```

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when [`user`](../http/struct.Request.md#method.user "method laravel::http::Request::user") fails or the policy method fails.

<a id="method.authorize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/request.rs#84)

#### `pub async fn authorize<U, Args, M>( &self, ability: impl Ability<U, Args, M>, args: Args, ) -> Result<(), Error>`

where U: [Authenticatable](../auth/trait.Authenticatable.md), Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Returns `Ok` when the policy method allows the request’s user to perform the action, as [`Authorizable::authorize`](../auth/trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") does. A guest gets a `403` unless the method takes an `Option<&User>`.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns the denial’s HTTP error when the policy denies the action. Also fails when [`user`](../http/struct.Request.md#method.user "method laravel::http::Request::user") fails or the policy method fails.

<a id="impl-Request-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#158)

### `impl Request`

<a id="method.from_http"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#161)

#### `pub fn from_http(request: Request<Body>) -> Request`

Wrap a request from the `http` crate. If middleware already read input from the body, that input comes along too.

<a id="method.into_http"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#253)

#### `pub fn into_http(self) -> Request<Body>`

Unwrap into a request from the `http` crate. Input already read from the body stays with the request, so a later [`from_http`](../http/struct.Request.md#method.from_http "associated function laravel::http::Request::from_http") doesn’t read the body again.

<a id="method.load_input"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#323)

#### `pub async fn load_input(&mut self) -> Result<(), Error>`

Read the body’s JSON or form input, and make a multipart form’s files available to [`validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate"). Once the body is read, later calls do nothing.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails with `413 Content Too Large` when the body is larger than its [`LimitBody`](../http/middleware/struct.LimitBody.md "struct laravel::http::middleware::LimitBody"), which defaults to 2 MB. It also fails with `413` in three cases: a multipart form is larger than its [`LimitUploads`](../http/middleware/struct.LimitUploads.md "struct laravel::http::middleware::LimitUploads"), which defaults to 16 MB, the form’s text fields together are larger than the `LimitBody`, or the form has more fields or files than the `server` config section allows. It fails with `400 Bad Request` when the body can’t be read or isn’t valid for its content type.

<a id="method.transform_input"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#401)

#### `pub fn transform_input( &mut self, transform: impl Fn(&mut Map<String, Value>) + Send + Sync + 'static, )`

Transform the input now, and any body input read later, without reading the body first.

``` rust
use laravel::http::{Middleware, Next, Request, Response};
use serde_json::Value;

struct LowercaseEmails;

impl Middleware for LowercaseEmails {
    async fn handle(&self, mut request: Request, next: Next) -> laravel::Result<Response> {
        request.transform_input(|input| {
            if let Some(Value::String(email)) = input.get_mut("email") {
                *email = email.to_lowercase();
            }
        });

        Ok(next.run(request).await)
    }
}
```

Transforms run in the order you add them, so the middleware that runs first transforms the input first. Transforms also apply to [`query`](../http/struct.Request.md#method.query "method laravel::http::Request::query").

<a id="method.method"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#412)

#### `pub const fn method(&self) -> &Method`

The request method.

<a id="method.uri"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#421)

#### `pub fn uri(&self) -> &Uri`

The URI as the client sent it, before routing strips a nested router’s prefix.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#429)

#### `pub fn path(&self) -> &str`

The path, such as `/users/1`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#434)

#### `pub fn url(&self) -> String`

The URL without the query string, such as `https://example.com/users`.

<a id="method.full_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#439)

#### `pub fn full_url(&self) -> String`

The URL with the query string, such as `https://example.com/users?page=2`.

<a id="method.origin"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#447)

#### `pub fn origin(&self) -> String`

The scheme and host the request was made to, with any port, such as `https://example.com`. Behind a trusted proxy, they come from the proxy’s forwarded headers.

<a id="method.host"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#453)

#### `pub fn host(&self) -> String`

The host the request was made to, without its port, such as `example.com`. Behind a trusted proxy, it comes from the proxy’s forwarded headers.

<a id="method.is_secure"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#459)

#### `pub fn is_secure(&self) -> bool`

Whether the request was made over HTTPS. Behind a trusted proxy, the proxy’s forwarded headers decide.

<a id="method.full_url_with_query"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#473)

#### `pub fn full_url_with_query<I, K, V>(&self, query: I) -> String`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = [(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>, V: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),

The full URL with the given query parameters added, replacing any parameters with the same names. Use it for links that change one parameter of the current page:

``` rust
let sorted_by_name = request.full_url_with_query([("sort", "name")]);
```

Replacing a list parameter such as `tags` also removes `tags[]` and `tags[0]`.

<a id="method.full_url_without_query"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#498)

#### `pub fn full_url_without_query<'a>( &self, names: impl IntoIterator<Item = &'a str>, ) -> String`

The full URL without the given query parameters. Use it for links that clear part of the current page’s query, such as the page number when a filter changes:

``` rust
let first_page = request.full_url_without_query(["page"]);
```

<a id="method.resembles"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#524)

#### `pub fn resembles(&self, pattern: &str) -> bool`

Whether the path matches a pattern, where `*` is a wildcard, as in `request.resembles("admin/*")`. Leading and trailing slashes don’t matter.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#530)

#### `pub fn header(&self, name: impl AsHeaderName) -> Option<&str>`

The value of a request header. When the header has several values, this returns the first. Returns `None` when the header is missing or its value isn’t visible ASCII.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#535)

#### `pub const fn headers(&self) -> &HeaderMap`

All request headers.

<a id="method.headers_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#540)

#### `pub const fn headers_mut(&mut self) -> &mut HeaderMap`

All request headers, mutably, so you can change them for the rest of the request.

<a id="method.bearer_token"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#546)

#### `pub fn bearer_token(&self) -> Option<&str>`

The token from an `Authorization: Bearer` header, with the scheme matched in any letter case. Returns `None` when there’s no such header or the token is empty.

<a id="method.ip"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#560)

#### `pub fn ip(&self) -> IpAddr`

The client’s IP address. Behind a [trusted proxy](../http/struct.MiddlewareConfig.md#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies"), it’s the address the proxy reports. Otherwise, it’s the address of the peer the server is connected to.

An IPv4 address stays IPv4, even when a server listening on `::` sees it as an IPv6 address such as `::ffff:203.0.113.5`. When the server doesn’t know the peer, such as for a request built by hand, the address is `0.0.0.0`.

<a id="method.cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#573)

#### `pub fn cookie(&self, name: &str) -> Option<String>`

A cookie’s value as the browser sent it. On routes in the `web` group, the value is already decrypted, and a value that fails to decrypt is `None`. Cookies you attach to a response don’t change the values the request returns.

<a id="method.encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#584)

#### `pub fn encrypter(&self) -> Result<&Encrypter, Error>`

The application’s encrypter.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the application has no valid encryption key.

<a id="method.ajax"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#589)

#### `pub fn ajax(&self) -> bool`

Whether the request’s `X-Requested-With` header marks it as an `XMLHttpRequest`.

<a id="method.prefetch"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#596)

#### `pub fn prefetch(&self) -> bool`

Whether the browser is prefetching the page. A request is a prefetch when its `Purpose`, `Sec-Purpose`, or `X-Moz` header is `prefetch`, in any letter case. This includes prerender requests with `Sec-Purpose: prefetch;prerender`.

<a id="method.wants_json"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#606)

#### `pub fn wants_json(&self) -> bool`

Whether the most preferred type in the `Accept` header is JSON, such as `application/json` or `application/vnd.api+json`.

<a id="method.acceptable_types"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#614)

#### `pub fn acceptable_types(&self) -> Vec<String>`

The content types that the `Accept` header lists, lowercased and sorted by quality value with the most preferred first. Types that the header rules out with `q=0` are left out.

<a id="method.accepts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#641)

#### `pub fn accepts(&self, types: &[&str]) -> bool`

Whether the client accepts any of the given content types. Each type may be a full type, such as `"text/csv"`, or a short name, such as `"csv"`. A request without an `Accept` header accepts anything.

<a id="method.prefers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#670)

#### `pub fn prefers<'a>(&self, types: &[&'a str]) -> Option<&'a str>`

The type that the client’s `Accept` header prefers among the given content types. Use it to respond in the format the client asks for, such as Markdown for an agent:

``` rust
use laravel::http::{IntoResponse, Response};

match request.prefers(&["text/html", "text/markdown"]) {
    Some("text/markdown") => Ok(markdown().with_header("content-type", "text/markdown")),
    _ => Ok(Response::new(laravel::view::view("page", ()))),
}
```

A type may be a short name, such as `"json"`. A client that asks for a more specific version of a type, such as `application/vnd.api+json` for `"json"`, prefers that type. A client whose most preferred type is `*/*` prefers the first type you list. Returns `None` when the client accepts none of the types or sent no `Accept` header.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#692)

#### `pub fn id(&self) -> Option<&str>`

The request’s ID, which every log line written while handling the request carries. Returns `None` for a request that didn’t pass through the application, such as one built by hand. To learn where the ID comes from, check out [`RequestId`](../http/struct.RequestId.md "struct laravel::http::RequestId").

<a id="method.extension"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#697)

#### `pub fn extension<T>(&self) -> Option<&T>`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

A value from the request extensions by its type, such as one an earlier middleware added.

<a id="method.extensions_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#702)

#### `pub const fn extensions_mut(&mut self) -> &mut Extensions`

The request extensions, to add values that later middleware and the handler can read.

<a id="method.content"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#725)

#### `pub const fn content(&self) -> Option<&Bytes>`

The body exactly as the client sent it. Use it to check a signature computed over the original bytes, or to read a body that isn’t a form or JSON:

``` rust
use laravel::OrAbort;

async fn stripe_webhook(request: laravel::http::Request) -> laravel::Result<&'static str> {
    let signature = request.header("stripe-signature").or_abort(400)?;
    verify(request.content().or_abort(400)?, signature)?;

    Ok("received")
}
```

Like the input, the body is read before a handler runs, and in middleware once the middleware calls [`load_input`](../http/struct.Request.md#method.load_input "method laravel::http::Request::load_input"). Until then, `content` returns `None`. It also returns `None` for a multipart body, because a multipart form’s files are written to disk rather than kept in memory.

<a id="impl-Request-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1030)

### `impl Request`

<a id="method.inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1034)

#### `pub fn inertia(&self) -> Option<Inertia>`

The request’s [`Inertia`](../inertia/struct.Inertia.md "struct laravel::inertia::Inertia"), or `None` on routes that don’t run Inertia’s middleware. New applications run it in the `web` group. An error renderer uses it to render a page, as in `request.inertia()?.render("Billing/CardDeclined", props)`.

<a id="impl-Request-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#9)

### `impl Request`

<a id="method.expects_json"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#13)

#### `pub fn expects_json(&self) -> bool`

Whether the client expects a JSON response. That’s the case when the request is for a route in the `api` group, when the client asked for JSON, or when it made an `XMLHttpRequest` that prefers no type in particular, such as with `Accept: */*`.

<a id="method.current_route"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#42)

#### `pub fn current_route(&self) -> Option<&CurrentRoute>`

The matched route, once the request has been routed. Returns `None` before routing, such as in global middleware, or when no route matched.

``` rust
if let Some(route) = request.current_route() {
    let uri = route.uri();
    let domain = route.domain();
}
```

<a id="method.route_is"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#49)

#### `pub fn route_is<H, T>(&self, handler: H) -> bool`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>,

Whether the matched route’s handler is the given handler, as in `route_is(users::show)`. Returns `false` before routing. To match several routes, match their paths with [`resembles`](../http/struct.Request.md#method.resembles "method laravel::http::Request::resembles").

<a id="method.route"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#66)

#### `pub fn route(&self, name: &str) -> Option<&str>`

A domain or path parameter of the matched route, such as `user` in `/users/{user}`. Returns `None` when the parameter is absent or no route has matched.

``` rust
let account = request.route("account");
let user = request.route("user");
```

<a id="method.route_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#89)

#### `pub fn route_as<T>(&self, name: &str) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

A domain or path parameter of the matched route, parsed into a type, as [`Params`](struct.Params.md "struct laravel::prelude::Params") parses a handler’s parameters.

``` rust
let team: i64 = request.route_as("team")?;
let month: Option<u8> = request.route_as("month")?;
```

Read an optional parameter as an `Option`, which is `None` when the parameter is absent.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails with a `404` when the parameter doesn’t parse, such as `/teams/laravel` for an `i64`, because the URL names no such page. Fails with a `500` when no route has matched, or when the route has no such parameter and `T` isn’t an `Option`.

<a id="method.model"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#137)

#### `pub async fn model<T>(&self, name: &str) -> Result<T, Error>`

where T: [RouteModel](../routing/trait.RouteModel.md),

The record that a route parameter names, found with its [`RouteModel`](../routing/trait.RouteModel.md "trait laravel::routing::RouteModel") implementation:

``` rust
let post: Post = request.model("post").await?;
```

The request finds each record once, so a later `model` call or [`Bound`](../routing/struct.Bound.md "struct laravel::routing::Bound") argument for the same parameter gets a copy without another lookup.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails with a `404` when the parameter doesn’t parse as the key, or when no record has the key. Fails with a `500` when the route has no such parameter, and with the lookup’s error when the record can’t be looked up.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context, as [`laravel::once`](../fn.once.md "fn laravel::once") does.

<a id="method.has_valid_signature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/request.rs#143)

#### `pub fn has_valid_signature(&self) -> bool`

Whether the application [signed](../url/fn.signed_route.md "fn laravel::url::signed_route") the request’s URL, and the signature hasn’t expired.

<a id="impl-Request-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/request.rs#7)

### `impl Request`

<a id="method.session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/request.rs#25)

#### `pub fn session(&self) -> Result<&Session, Error>`

The request’s session, available on routes in the `web` group:

``` rust
use laravel::http::{Redirect, Request};

async fn store(request: Request) -> laravel::Result<Redirect> {
    request.session()?.flash("status", "Saved!");

    Ok(Redirect::back())
}
```

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails with a `500` when the request has no session. Only routes in the `web` group have a session, which [`StartSession`](../session/struct.StartSession.md "struct laravel::session::StartSession") starts. Global middleware run before the session starts, so they don’t see it either.

<a id="method.old"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/request.rs#39)

#### `pub fn old<T>(&self, path: &str) -> Option<T>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The input flashed for this request by a previous form submission, by dot-notation path. Reading the input doesn’t consume it. Returns `None` when the field was absent, its value isn’t a `T`, or this request has no session.

``` rust
let name: Option<String> = request.old("name");
let tags = request.old::<Vec<String>>("tags").unwrap_or_default();
```

<a id="impl-Request-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#14)

### `impl Request`

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#33)

#### `pub fn json<T>(&self) -> Result<T, Error>`

where T: [FromInput](../validation/trait.FromInput.md),

Returns the JSON body deserialized into a type, whatever its shape: an object, a list such as a batch of items, or a single value. Request input holds only objects, so a handler reads a list or a single value with this method. The type must implement [`FromInput`](../validation/trait.FromInput.md "trait laravel::validation::FromInput").

``` rust
async fn import(request: laravel::http::Request) -> laravel::Result<String> {
    let items: Vec<Item> = request.json()?;
    Ok(format!("{} items", items.len()))
}
```

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Returns a `400` error when the body isn’t JSON or is a multipart form. Like [`parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse"), returns a `422` error that names the field when the body doesn’t fit the type. In middleware that hasn’t read the body with [`load_input`](../http/struct.Request.md#method.load_input "method laravel::http::Request::load_input"), returns a `500` error.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#83)

#### `pub fn validate<T>( &self, ) -> impl Future<Output = Result<T, ValidationError>> + Send`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [ValidatesRequest](../validation/trait.ValidatesRequest.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Decodes and validates the request’s input with the rules declared on `T`.

First, `T`’s [`authorize`](../validation/trait.ValidatesRequest.md#tymethod.authorize "associated function laravel::validation::ValidatesRequest::authorize") runs. Then the input decodes into `T`, and `T`’s [`rules`](../validation/trait.ValidatesRequest.md#method.rules "method laravel::validation::ValidatesRequest::rules") runs with `&self` to return the rules to validate against the decoded value. When a field doesn’t decode, only the declared rules check the other fields. The error lists both decoding errors and rule errors together, even when one field’s error prevents the type from being constructed.

<a id="errors-10"></a>

##### [§](#errors-10)Errors

Returns [`ValidationError::Invalid`](../validation/enum.ValidationError.md#variant.Invalid "variant laravel::validation::ValidationError::Invalid") when fields don’t pass. As a response, that error is a `422` for JSON and API requests. A browser request with a session gets a redirect back with the errors and old input, without passwords.

Returns [`ValidationError::Failed`](../validation/enum.ValidationError.md#variant.Failed "variant laravel::validation::ValidationError::Failed") with a `403` when `authorize` returns `false`. It also returns `Failed` with the error of `authorize`, `rules`, or an async rule that couldn’t run. Match `Invalid` to render the form yourself, or propagate the error with `?` for the standard responses.

``` rust
#[derive(serde::Deserialize, laravel::validation::Validate)]
#[validate(anyone)]
struct StorePost {
    #[validate(bail, required, max_length(255))]
    title: String,
}

let post: StorePost = request.validate().await?;
```

<a id="method.parse"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#174)

#### `pub fn parse<T>(&self) -> Result<T, Error>`

where T: [FromInput](../validation/trait.FromInput.md),

Deserializes all of the request’s non-file input into a type that implements [`FromInput`](../validation/trait.FromInput.md "trait laravel::validation::FromInput"), such as a struct marked with `#[laravel::input]`.

Forms send every value as text, so numbers and booleans are parsed from the text. For example, `age=42` reads as a `u32`, and a checked checkbox’s `on` reads as `true`.

Nested fields such as `address[city]` or `items[0][sku]` deserialize into nested structs and lists. A list holds its entries in index order, even when the form sends `items[1]` before `items[0]`. A `null` field counts as missing unless its type is an `Option`.

<a id="errors-11"></a>

##### [§](#errors-11)Errors

Returns an \[`InvalidInput`\] error, a `422 Unprocessable Content`, that names each field that doesn’t match the type. For example, a missing `email` field gets the message “The email field is required.” The error names at most 1,000 fields. For input of more than about a thousand values, it names only the first missing fields.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/request.rs#222)

#### `pub async fn query<T>(&self) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [QueryInput](../http/trait.QueryInput.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Deserializes and validates the query string alone into a [`QueryInput`](../http/trait.QueryInput.md "trait laravel::http::QueryInput") type, ignoring the body, so a body field can’t stand in for a query parameter. Values are parsed from text as [`parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse") parses them, and input middleware such as `TrimStrings` and `ConvertEmptyStringsToNull` apply.

Mark the struct with `#[laravel::query]`. Fields with a fallback (`Option<T>`, `#[default]`, `#[default = expr]`, or `#[serde(default)]`) are lenient: missing, blank (`?q=`), or invalid (`?page=abc`) values fall back to `None` or their default. Fields without a fallback are required.

``` rust
#[laravel::query]
struct Search {
    #[default]
    q: String,
    #[default = 1]
    page: u32,
}

let search: Search = request.query().await?;
```

<a id="errors-12"></a>

##### [§](#errors-12)Errors

Returns a `400 Bad Request` wrapping an \[`InvalidInput`\] when a required parameter (one without `Option` or a default) is missing, blank, or invalid, or when so many fields fail that validation stops early. API clients receive a `400` JSON response with the field errors, and browsers receive a `400` error page rather than a redirect. Any operational failure from an async validation rule (such as a database outage) is returned with its original error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#78)

### `impl Debug for Request`

Shows the request without its credentials. It redacts the `Cookie`, `Authorization`, and `Proxy-Authorization` headers and every password field, and it shows the query string only as part of the input. The password fields are the ones named `password`, `password_confirmation`, or `current_password`, plus the [`Password`](../hash/struct.Password.md "struct laravel::hash::Password") fields of any input type that validated the request, along with their confirmations.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#79)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequest%3CS%3E-for-Request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#795)

### impl\<S\> [FromRequest](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequest.html)\<S\> for [Request](../http/struct.Request.md)

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#796)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/request.rs#798)

#### `async fn from_request( request: Request<Body>, _state: &S, ) -> Result<Request, Error>`

Perform the extraction.
