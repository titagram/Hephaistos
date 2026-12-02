> Laravel Rust 0.1.4 · `laravel::errors::Errors` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/errors/struct.Errors.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#111)

[laravel](../index.md)::[errors](index.md)

# Struct Errors 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#111)

``` rust
pub struct Errors { /* private fields */ }
```

How the application reports and renders errors. You configure it with [`ApplicationBuilder::with_errors`](../foundation/struct.ApplicationBuilder.md#method.with_errors), and service providers configure it with [`Registrar::errors`](../container/struct.Registrar.md#method.errors).

Later registrations take precedence. The application’s registrations run after every provider’s, so they replace a package’s status or renderer for a type.

By default, the error handler logs server errors. Errors render as JSON for requests that expect JSON, and as an HTML page otherwise, with full details when `APP_DEBUG` is on.

``` rust
use laravel::errors::Errors;
use laravel::http::{IntoResponse, StatusCode};

#[derive(Debug)]
struct PaymentFailed;

impl std::fmt::Display for PaymentFailed {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("The payment failed")
    }
}

impl std::error::Error for PaymentFailed {}

fn configure(errors: &mut Errors) {
    errors
        .status::<PaymentFailed>(StatusCode::PAYMENT_REQUIRED)
        .render(|_: &PaymentFailed, _request, status| {
            Some((status, "Please update your card"))
        });
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#149)

### `impl Errors`

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#171)

#### `pub fn status<E>(&mut self, status: impl IntoStatusCode) -> &mut Errors`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Respond to errors of a type with a status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), when `?` converts them. A status given when the error is created, such as with [`Error::new`](../struct.Error.md#method.new "associated function laravel::Error::new"), takes precedence. Errors with a client status, such as a `402`, are expected outcomes. Laravel doesn’t report them, and they never get the debug page.

``` rust
fn configure(errors: &mut Errors) {
    errors.status::<PaymentFailed>(402);
}
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a valid status code.

<a id="method.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#215)

#### `pub fn render<E, R>( &mut self, render: impl Fn(&E, &Request, StatusCode) -> Option<R> + Send + Sync + 'static, ) -> &mut Errors`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, R: [IntoResponse](../http/trait.IntoResponse.md),

Render errors of a type with the given function, instead of the default rendering. The function receives the error, the request, and the error’s status. It returns a response, or `None` to fall back to the next renderer for the type and then to the default rendering.

The error handler sends the response as it is, so give the response the status, and render JSON when the request [expects it](../http/struct.Request.md#method.expects_json "method laravel::http::Request::expects_json"). If your application uses Inertia, render a page with `request.inertia()?.render(..)`.

``` rust
fn configure(errors: &mut Errors) {
    errors.status::<CardDeclined>(402).render(|error: &CardDeclined, request, status| {
        if request.expects_json() {
            let body = Json(serde_json::json!({ "message": error.to_string() }));

            return Some((status, body).into_response());
        }

        Some((status, "Please use another card").into_response())
    });
}
```

The error handler tries the renderers registered later first, so the application’s renderers replace a package’s.

<a id="method.report"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#236)

#### `pub fn report<E>( &mut self, report: impl Fn(&E) + Send + Sync + 'static, ) -> &mut Errors`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Report errors of a type with the given function, such as to an error tracker, in addition to logging them. The function receives only failures, which are errors with a `5xx` status. Errors with a client status, such as a `404`, are expected outcomes, so Laravel doesn’t report them.

A reporter that panics doesn’t stop the request. The error handler logs the panic and still sends the error response.

<a id="method.report_all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#254)

#### `pub fn report_all( &mut self, report: impl Fn(&Error) + Send + Sync + 'static, ) -> &mut Errors`

Report every failure with the given function, whatever the error’s type. As with [`report`](#method.report "method laravel::errors::Errors::report"), a reporter that panics doesn’t stop the request.

Laravel also logs failures at the `error` level, with the request’s context. A `tracing` layer added with [`with_logging`](../foundation/struct.ApplicationBuilder.md#method.with_logging), such as Sentry’s, therefore receives them without a reporter.

<a id="method.dont_report"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#261)

#### `pub fn dont_report<E>(&mut self) -> &mut Errors`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Never report errors of a type. The error handler neither logs them nor passes them to the reporters, but they still render as usual.

<a id="method.dont_flash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#277)

#### `pub fn dont_flash<I, S>(&mut self, fields: I) -> &mut Errors`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Never flash these input fields, named by dot-notation path, as old input. Laravel never flashes `password`, `password_confirmation`, or `current_password` either. The list applies when an invalid browser form redirects back, and to [`Redirect::with_input`](../http/struct.Redirect.md#method.with_input "method laravel::http::Redirect::with_input").

``` rust
fn configure(errors: &mut Errors) {
    errors.dont_flash(["ssn", "card.cvc"]);
}
```

<a id="method.respond"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#299)

#### `pub fn respond( &mut self, respond: impl Fn(Response, &Error, &Request) -> Response + Send + Sync + 'static, ) -> &mut Errors`

Adjust every rendered error response, such as to render error pages with Inertia. The function receives the response, the error, and the request, and returns the response to send. The functions run in the order you register them, and each receives the previous function’s response.

``` rust
fn configure(errors: &mut Errors) {
    errors.respond(|response, _error, _request| {
        response.with_header("cache-control", "no-store")
    });
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#110)

### `impl Clone for Errors`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#110)

#### `fn clone(&self) -> Errors`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#308)

### `impl Debug for Errors`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/errors/mod.rs#309)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/defaults.rs#32)

### `impl Default for Errors`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/defaults.rs#33)

#### `fn default() -> Errors`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
