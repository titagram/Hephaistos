> Laravel Rust 0.1.4 · `laravel::view::View` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.View.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#101)

[laravel](../index.md)::[view](index.md)

# Struct View 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#101)

``` rust
pub struct View { /* private fields */ }
```

A view to render with some data, created by [`view`](../fn.view.md "fn laravel::prelude::view"). It renders when it is sent as a response or when you call [`render`](#method.render "method laravel::view::View::render").

As a response, it is `200 OK` with `text/html`. When it fails to render, the response is the error page instead.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/input.rs#37)

### `impl View`

<a id="method.with_input"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/input.rs#76)

#### `pub fn with_input(self, request: &Request) -> View`

Give the view the request’s input as old input, so the template’s `old(..)` helper reads it when rendering a form directly (such as a `422` fragment response without a redirect).

Laravel leaves out uploaded files, the top-level `password`, `password_confirmation`, and `current_password` fields, the fields given to [`Errors::dont_flash`](../errors/struct.Errors.md#method.dont_flash "method laravel::errors::Errors::dont_flash"), and, once the request has been validated, every [`Password`](../hash/struct.Password.md "struct laravel::hash::Password") field at any depth, with its confirmation.

``` rust
use laravel::http::{IntoResponse, Request, Response, StatusCode};
use laravel::validation::{Validate, ValidationError};
use laravel::view::{data, view};

#[derive(serde::Deserialize, Validate)]
#[validate(anyone)]
struct StorePost {
    #[validate(required)]
    title: String,
}

async fn store(request: Request) -> laravel::Result<Response> {
    let _form = match request.validate::<StorePost>().await {
        Ok(form) => form,
        Err(ValidationError::Invalid(errors)) => {
            return Ok(view("posts.create", data! {})
                .with_errors(errors)
                .with_input(&request)
                .fragment("form")
                .into_response()
                .with_status(StatusCode::UNPROCESSABLE_ENTITY));
        }
        Err(ValidationError::Failed(error)) => return Err(error),
    };

    Ok(Response::new("saved"))
}
```

<a id="impl-View-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/responses.rs#33)

### `impl View`

<a id="method.with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/responses.rs#56)

#### `pub fn with_errors(self, errors: impl Borrow<InvalidInput>) -> View`

Gives the view a form’s field messages as `errors`, in place of the messages the session flashed. Every view has an `errors` map, which is empty when there are no messages, so a template can always look up a field’s messages.

Messages for a named [form](../validation/struct.InvalidInput.md#method.for_form "method laravel::validation::InvalidInput::for_form"), or for the form of the type the request validated, go in `form_errors` instead, under the form’s name. Templates read them with `error("email", form="login")`.

``` rust
async fn store(email: String) -> (StatusCode, View) {
    match check(&email) {
        Ok(()) => (StatusCode::OK, view("signup.done", ())),
        Err(errors) => (
            StatusCode::UNPROCESSABLE_ENTITY,
            view("signup.form", data! { email }).with_errors(errors).fragment("form"),
        ),
    }
}
```

<a id="impl-View-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#112)

### `impl View`

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#113)

#### `pub fn with_cookie(self, cookie: impl Into<Cookie>) -> View`

Send a cookie with this response. A `(name, value)` pair uses the default attributes, and a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") sets its own. The cookie replaces any cookie that this response already sends with the same name, path, and domain.

``` rust
use laravel::http::{Redirect, Response};

let response = Response::new("Saved").with_cookie(("theme", "dark"));
let redirect = Redirect::to("/").with_cookie(("theme", "dark"));
```

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#113)

#### `pub fn without_cookie(self, cookie: impl Into<Removal>) -> View`

Remove a browser cookie by sending an expired cookie. A name uses the default path and domain. To match a custom path or domain, pass a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie"). The cookie values that the current request returns stay unchanged.

``` rust
use laravel::http::Response;
use laravel::cookie::Cookie;

let response = Response::new("Signed out")
    .without_cookie("remember")
    .without_cookie(Cookie::new("tour", "").path("/admin"));
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#113)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> View`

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

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#113)

#### `pub fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> View`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, such as `.with_headers([("x-one", "1"), ("x-two", "2")])`. Each header replaces any header with the same name, so when the list holds a name twice, the last value wins.

A name or value that isn’t a valid header turns the response into a `500` error when the response is sent.

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#121)

#### `pub fn with_status(self, status: impl IntoStatusCode) -> View`

Respond with another status, such as `422` or `StatusCode::UNPROCESSABLE_ENTITY`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a valid status code.

<a id="method.with_html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#142)

#### `pub fn with_html(self, name: impl Into<String>, markup: Html) -> View`

Gives the view markup to display without escaping, such as HTML rendered from trusted Markdown. The markup replaces any data with the same name.

``` rust
async fn show() -> View {
    let body = render_markdown("# Hello");

    view("posts.show", data! { title => "Hello" }).with_html("body", body)
}
```

<a id="method.fragment"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#161)

#### `pub fn fragment(self, block: impl Into<String>) -> View`

Renders only the `{% block %}` named `block`, rather than the whole page, such as to replace part of a page from a JavaScript request.

``` rust
async fn search(partial: bool) -> View {
    let results = vec!["Taylor"];
    let page = view("users.index", data! { results });

    if partial { page.fragment("results") } else { page }
}
```

<a id="method.fragment_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#168)

#### `pub fn fragment_if(self, condition: bool, block: impl Into<String>) -> View`

Renders only one block when `condition` is true, as in `view(..).fragment_if(partial, "results")`.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#174)

#### `pub fn name(&self) -> &str`

The view’s name.

<a id="method.data"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#180)

#### `pub const fn data(&self) -> &ViewData`

The view’s own data, without the data shared with every view.

<a id="method.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#195)

#### `pub fn render(&self) -> Result<Html, Error>`

Renders the view to HTML, with the shared data and the session’s form errors.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with a `500` when the view can’t be found, its data can’t be serialized or isn’t a map, or its engine fails to render it.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside of the application, such as in a plain unit test.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#100)

### `impl Clone for View`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#100)

#### `fn clone(&self) -> View`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#100)

### `impl Debug for View`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#100)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CView%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#676)

### `impl From<View> for EventData`

Converts a view into event data, which renders the view when the event is sent.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#677)

#### `fn from(view: View) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CView%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#377)

### `impl From<View> for Body`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#378)

#### `fn from(view: View) -> Body`

Converts to this type from the input type.

<a id="impl-IntoResponse-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#291)

### `impl IntoResponse for View`

Renders the view, or the error that kept the view from rendering. The view’s name and data stay on the response for [`assert_view_is`](../testing/struct.TestResponse.md#method.assert_view_is) in tests.

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#292)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status-1"></a>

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

<a id="impl-ViewInternals-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#258)

### `impl ViewInternals for View`

<a id="method.render_for_mail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#260)

#### `fn render_for_mail(&self, format: Format) -> Result<Html, Error>`

Renders the view for an email, without the current request’s shared data, session, and form errors. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/view/trait.ViewInternals.html#tymethod.render_for_mail)
