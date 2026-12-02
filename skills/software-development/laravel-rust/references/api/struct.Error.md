> Laravel Rust 0.1.4 · `laravel::Error` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/struct.Error.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#59)

[laravel](index.md)

# Struct Error 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#59)

``` rust
pub struct Error(/* private fields */);
```

An error that handlers and middleware can return.

Any error type converts into an `Error` with `?`, including [`anyhow::Error`](https://docs.rs/anyhow/1.0.104/x86_64-unknown-linux-gnu/anyhow/struct.Error.html "struct anyhow::Error"). A converted error responds with a `500 Internal Server Error`, unless the application [maps its type to a status](errors/struct.Errors.md#method.status) or the type [derives one](errors/derive.Status.md "derive laravel::errors::Status"). Context added with [`ErrorContext`](trait.ErrorContext.md "trait laravel::ErrorContext") shows on the debug page and in the logs while keeping the original error’s type:

``` rust
use laravel::prelude::*;

async fn license() -> laravel::Result<String> {
    let license = tokio::fs::read_to_string("license.txt")
        .await
        .context("the license can't be read")?;

    Ok(license)
}
```

[`abort`](fn.abort.md "fn laravel::abort") and the related helpers create HTTP errors with other statuses. The application’s [error handler](errors/struct.Errors.md) reports and renders every error.

An error does nothing until it’s returned. A `laravel::abort(403);` statement on its own doesn’t stop the handler, so the compiler warns about it. The [`abort!`](macro.abort.md "macro laravel::abort") macro returns the error for you:

[ⓘ](struct.Error.md)

``` rust
#![deny(unused_must_use)]

fn update(authorized: bool) -> laravel::Result<()> {
    if !authorized {
        laravel::abort(403); // Use `laravel::abort!(403);` to return the error...
    }

    Ok(())
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#76)

### `impl Error`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#84)

#### `pub fn new<E>(status: impl IntoStatusCode, error: E) -> Error`

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](https://docs.rs/anyhow/1.0.104/x86_64-unknown-linux-gnu/anyhow/struct.Error.html)\>,

Wraps an error and gives it a status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), such as `Error::new(402, PaymentFailed)`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a status code.

<a id="method.msg"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#114)

#### `pub fn msg(message: impl Into<String>) -> Error`

Creates a `500` error whose message is for developers, such as `Error::msg("the import file has no header row")`.

The error is a failure, so the error handler reports it. Outside debug mode, responses leave the message out. To show a message to the application’s users, use `abort_with`.

``` rust
fn header(lines: &[&str]) -> laravel::Result<String> {
    let Some(header) = lines.first() else {
        return Err(laravel::Error::msg("the import file has no header row"));
    };

    Ok(header.to_string())
}

let error = header(&[]).unwrap_err();

assert_eq!(error.status(), 500);
assert_eq!(error.to_string(), "the import file has no header row");
```

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#152)

#### `pub fn with_header<K, V>(self, name: K, value: V) -> Error`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, \<K as [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html), V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>, \<V as [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

Adds a header to the error’s response, such as `Retry-After` on a `429` or `WWW-Authenticate` on a `401`:

``` rust
use laravel::http::header;

return Err(laravel::abort(429).with_header(header::RETRY_AFTER, "60"));
```

The response includes the header however the error is rendered, unless the response already has a header with that name.

If the name or value isn’t valid in a header, the response leaves the header out and Laravel logs a warning. The error keeps its status either way.

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#201)

#### `pub fn status(&self) -> StatusCode`

Returns the error’s status.

This is the status that [`abort`](fn.abort.md "fn laravel::abort") or [`Error::new`](#method.new "associated function laravel::Error::new") gave the error. If the error wasn’t given one, it’s the status its type derives with [`#[status(..)]`](errors/derive.Status.md "derive laravel::errors::Status"), and otherwise `500`.

If the error wasn’t given a status and the application [maps its type](errors/struct.Errors.md#method.status) to one, the response uses the mapped status instead of the one `status` returns.

<a id="method.type_name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#218)

#### `pub fn type_name(&self) -> &'static str`

Returns the name of the type the error had when it converted into an `Error`, for diagnostics.

An error from anyhow is an `anyhow::Error`. As with [`std::any::type_name`](https://doc.rust-lang.org/nightly/core/any/fn.type_name.html "fn core::any::type_name"), the exact spelling can change between Rust versions, so use [`is`](#method.is "method laravel::Error::is") to check the type.

<a id="method.is"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#227)

#### `pub fn is<E>(&self) -> bool`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns whether the error is of type `E`.

Context added with anyhow doesn’t hide the type, so an `io::Error` with context is still an `io::Error`.

<a id="method.downcast_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#238)

#### `pub fn downcast_ref<E>(&self) -> Option<&E>`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Returns the error as type `E`, or `None` when it’s another type.

Like [`is`](#method.is "method laravel::Error::is"), it looks through context added with anyhow.

<a id="method.chain"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#254)

#### `pub fn chain(&self) -> impl Iterator<Item = &(dyn Error + 'static)>`

Returns the error and the errors that caused it, outermost first, starting with any [context](#method.context "method laravel::Error::context").

<a id="method.context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#284)

#### `pub fn context(self, context: impl Display) -> Error`

Adds a message that says what the application was doing when the error happened, for the logs and the developer.

The context becomes the error’s message, and the earlier message becomes its cause:

``` rust
async fn invoice(id: u64) -> laravel::Result<String> {
    let invoice = find(id)
        .await
        .map_err(|error| error.context(format!("the invoice `{id}` can't be loaded")))?;

    Ok(invoice)
}
```

The error keeps its type for [`is`](#method.is "method laravel::Error::is"), its status, its headers, its causes, and its [location](#method.location "method laravel::Error::location").

Responses leave the context out. A client error, such as a `404`, shows the message of the error that set its status. A server error shows the context only on the debug page.

<a id="method.location"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#300)

#### `pub fn location(&self) -> Option<&'static Location<'static>>`

Returns where the error originated: the `?` that converted it, or the call to [`abort`](fn.abort.md "fn laravel::abort") or [`Error::new`](#method.new "associated function laravel::Error::new").

An error that a framework call returns, such as reading a file from a disk or running a process, points to that call, even when the call is async. An error from a view that fails to render points to where the view was created, and an error for a missing handler dependency points to the route’s registration. Unlike a [backtrace](#method.backtrace "method laravel::Error::backtrace"), the location costs nothing to keep. An error from a handler’s panic has no location, because the panic message already says where it happened.

<a id="method.backtrace"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#318)

#### `pub fn backtrace(&self) -> Option<&Backtrace>`

Returns the backtrace captured where the wrapped error was created.

It returns `None` unless the `RUST_BACKTRACE` or `RUST_LIB_BACKTRACE` environment variable enables backtraces.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#58)

### `impl Clone for Error`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#58)

#### `fn clone(&self) -> Error`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#603)

### `impl Debug for Error`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#604)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#518)

### `impl Display for Error`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#519)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-From%3CE%3E-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#452)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<E\> for [Error](struct.Error.md)

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](https://docs.rs/anyhow/1.0.104/x86_64-unknown-linux-gnu/anyhow/struct.Error.html)\>,

Anything that converts into `anyhow::Error` converts with `?`. That includes every error type and `anyhow::Error` itself.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#457)

#### `fn from(error: E) -> Error`

Converts to this type from the input type.

<a id="impl-From%3CError%3E-for-Box%3Cdyn+Error+%2B+Send+%2B+Sync%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#465)

### `impl From<Error> for Box<dyn Error + Send + Sync>`

An error boxed for a library that takes any error, such as a fallible Inertia prop. Unboxing the error restores it whole, with its status, headers, and location.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#466)

#### `fn from(error: Error) -> Box<dyn Error + Send + Sync>`

Converts to this type from the input type.

<a id="impl-From%3CValidationError%3E-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#58)

### `impl From<ValidationError> for Error`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#60)

#### `fn from(error: ValidationError) -> Error`

Converts to this type from the input type.

<a id="impl-IntoResponse-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

### `impl IntoResponse for Error`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#163)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](http/struct.Response.md "struct laravel::http::Response"). [Read more](http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="impl-IntoResponse-for-Error-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/errors/report.rs#169)

### `impl IntoResponse for Error`

Returning an error from a handler responds with its status. The error boundary around the handler then reports and renders the error.

<a id="method.into_response-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/errors/report.rs#170)

#### `fn into_response(self) -> Response<Body>`

Create a response.
