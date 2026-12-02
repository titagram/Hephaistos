> Laravel Rust 0.1.4 · `laravel::prelude::Redirect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Redirect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#23)

[laravel](../index.md)::[prelude](index.md)

# Struct Redirect 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#23)

``` rust
pub struct Redirect { /* private fields */ }
```

A redirect, with a `302 Found` status by default.

``` rust
use laravel::http::Redirect;

async fn store() -> Redirect {
    // ...
    Redirect::route(users::show, 1).with("status", "User created!")
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/redirect.rs#9)

### `impl Redirect`

<a id="method.intended"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/redirect.rs#29)

#### `pub fn intended<H, T>(fallback: H, parameters: impl RouteParams) -> Redirect`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>,

Redirects to the page a guest tried to visit before [`Authenticate`](../auth/struct.Authenticate.md "struct laravel::auth::Authenticate") sent them to log in. Without an intended page, it redirects to `fallback`’s route, with `parameters` given as [`route`](../url/fn.route.md "fn laravel::url::route") takes them. The session forgets the intended page once a redirect uses it.

``` rust
use laravel::http::Redirect;

async fn login() -> Redirect {
    // Log the user in...
    Redirect::intended(dashboard::show, ())
}
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside an application context.

<a id="impl-Redirect-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/input.rs#11)

### `impl Redirect`

<a id="method.with_input"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/input.rs#28)

#### `pub fn with_input(self, request: &Request) -> Redirect`

Flash the request’s input as old input, which the next page reads with [`old`](../http/struct.Request.md#method.old "method laravel::http::Request::old"). Laravel leaves out the top-level `password`, `password_confirmation`, and `current_password` fields, the fields given to [`Errors::dont_flash`](../errors/struct.Errors.md#method.dont_flash "method laravel::errors::Errors::dont_flash"), and, once the request has been validated, every [`Password`](../hash/struct.Password.md "struct laravel::hash::Password") field at any depth, with its confirmation.

``` rust
use laravel::http::{Redirect, Request};

async fn store(request: Request) -> Redirect {
    // A check of your own fails...

    Redirect::back().with_input(&request)
}
```

<a id="impl-Redirect-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#30)

### `impl Redirect`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#31)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> Redirect`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#31)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> Redirect`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#31)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> Redirect`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name, including one the response would otherwise send:

``` rust
use laravel::view::{View, view};

async fn report() -> View {
    view("reports.show", ()).with_header("cache-control", "no-store")
}
```

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#31)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Redirect`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#35)

#### `pub fn to(uri: impl Into<String>) -> Redirect`

Redirect to a path or URL. If the target isn’t a valid header value, the response is a `500` instead.

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#56)

#### `pub fn status(self, status: impl IntoStatusCode) -> Redirect`

Respond with the given status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), such as `303` for See Other.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the number isn’t a valid status code.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#77)

#### `pub fn with(self, key: impl Into<String>, value: impl Serialize) -> Redirect`

Flash data to the session along with the redirect, such as a status message for the next page.

``` rust
use laravel::http::Redirect;

async fn update() -> Redirect {
    // ...
    Redirect::back().with("status", "Profile updated!")
}
```

Flashing needs the session, so `with` is for routes in the `web` group. On other routes, the redirect drops the data and logs a warning. A value that can’t be serialized as JSON isn’t flashed and is logged as an error, as with [`Session::flash`](struct.Session.md#method.flash "method laravel::prelude::Session::flash").

<a id="method.with_query"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#97)

#### `pub fn with_query(self, query: impl Serialize) -> Redirect`

Append query parameters to the target URL, preserving any existing query string and fragment. Pass key-value pairs, such as `[("tab", "comments")]`, or any `Serialize` struct of single values (where `None` fields are omitted).

``` rust
use laravel::http::Redirect;

async fn comment() -> Redirect {
    // Store the comment...
    Redirect::route(posts::show, 1)
        .with_query([("tab", "comments")])
        .with_fragment("comment-12")
}
```

<a id="method.with_fragment"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#130)

#### `pub fn with_fragment(self, fragment: impl AsRef<str>) -> Redirect`

Add a fragment to the target URL, such as `comment-12` for `#comment-12`, replacing any fragment the URL already has.

``` rust
use laravel::http::Redirect;

async fn comment() -> Redirect {
    // Store the comment...
    Redirect::route(posts::show, 1).with_fragment("comment-12")
}
```

<a id="method.permanent"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#141)

#### `pub fn permanent(self) -> Redirect`

Respond with `301 Moved Permanently`.

<a id="impl-Redirect-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#346)

### `impl Redirect`

<a id="method.route"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#357)

#### `pub fn route<H, T>(handler: H, parameters: impl RouteParams) -> Redirect`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>,

Redirect to the route a handler handles, with parameters as [`route`](../url/fn.route.md "fn laravel::url::route") takes them.

When the URL can’t be built, such as when the handler handles no route or a parameter is missing, the response is that error instead. The error handler reports and renders the error as it does an error returned with `?`.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside an application context.

<a id="impl-Redirect-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/redirect.rs#6)

### `impl Redirect`

<a id="method.back"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/redirect.rs#14)

#### `pub fn back() -> Redirect`

Redirect back to the previous page. That’s the request’s `Referer`, or else the last page the session saw, or else the application’s URL.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics outside an application context.

<a id="impl-Redirect-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/responses.rs#11)

### `impl Redirect`

<a id="method.with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/responses.rs#20)

#### `pub fn with_errors(self, errors: impl Borrow<InvalidInput>) -> Redirect`

Flashes validation messages to the session for the next page, where views and Inertia pages read them as `errors`. Like [`with`](../http/struct.Redirect.md#method.with "method laravel::http::Redirect::with"), it requires a session.

The messages are stored under the name of their [form](../validation/struct.InvalidInput.md#method.for_form "method laravel::validation::InvalidInput::for_form"). Errors without an explicit name use the request’s `_form` field or the validated type’s form, such as `login` for a handler that took a `Valid<Login>` with `#[validate(form = "login")]`. Calling this for two different forms flashes both sets of errors. Calling it again for the same form replaces that form’s earlier errors.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#21)

### `impl Debug for Redirect`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#21)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoResponse-for-Redirect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#146)

### `impl IntoResponse for Redirect`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/redirect.rs#147)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.
