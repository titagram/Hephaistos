> Laravel Rust 0.1.4 · `laravel::prelude` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/prelude.rs#1)

[laravel](../index.md)

# Module prelude 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/prelude.rs#1)

The traits and types most handlers and route files use, in one import:

``` rust
use laravel::prelude::*;

#[laravel::input]
struct Profile {
    name: Option<String>,
}

async fn show(request: Request) -> laravel::Result<Redirect> {
    let name = request.parse::<Profile>()?.name.or_abort(422)?;
    Ok(Redirect::back())
}
```

Its traits add methods to existing types, such as `context` on results, `or_abort` on options, `snake` on strings, `is_past` on dates, and `with_cookie` on responses. Those methods work only while the trait is in scope. Import everything else from its module, such as `laravel::foundation::ServiceProvider`, so the module’s name appears at the top of the file.

The prelude leaves out [`Result`](../type.Result.md "type laravel::Result") and [`Error`](../struct.Error.md "struct laravel::Error"), which would shadow the standard library’s. Write them as `laravel::Result` and `laravel::Error`.

Tests import [`laravel::testing::prelude`](../testing/prelude/index.md "mod laravel::testing::prelude") instead, which adds the test clients’ traits.

<a id="reexports"></a>

## Re-exports

`pub use crate::feature::`[<code>OptionalFeatures</code>](../feature/trait.OptionalFeatures.md)` as _;`

`pub use crate::foundation::`[<code>Application</code>](../foundation/struct.Application.md)`;`

`pub use crate::model::`[<code>ModelList</code>](../model/trait.ModelList.md)` as _;`

`pub use crate::model::`[<code>MorphRelation</code>](../model/trait.MorphRelation.md)` as _;`

`pub use crate::model::`[<code>Relation</code>](../model/trait.Relation.md)` as _;`

`pub use crate::validation::`[<code>DatabaseRules</code>](../validation/trait.DatabaseRules.md)`;`

<a id="macros"></a>

## Macros

[redirect](macro.redirect.md)  
Build a [`Redirect`](../http/struct.Redirect.md "struct laravel::http::Redirect") to a route from its handler and optional parameters.

[route](macro.route.md)  
Build the absolute URL of a route from its handler and optional parameters.

<a id="structs"></a>

## Structs

[Authenticated](struct.Authenticated.md)  
The logged-in user, for handlers that only logged-in users should reach. `Authenticated` dereferences to the user.

[Inject](struct.Inject.md)  
A service from the container, as a handler or middleware argument.

[Json](struct.Json.md)  
A JSON request body deserialized into `T`, or a JSON response serialized from `T`.

[Params](struct.Params.md)  
A handler argument that parses the route’s domain and path parameters into `T`.

[Query](struct.Query.md)  
Request query string parameters parsed into `T`.

[Redirect](struct.Redirect.md)  
A redirect, with a `302 Found` status by default.

[Request](struct.Request.md)  
An incoming request: its URL, headers, cookies, input, uploaded files, session, and route.

[Response](struct.Response.md)  
An HTTP response. Anything a handler returns becomes one, and middleware get one from `next.run(request)`.

[Router](struct.Router.md)  
Registers routes. Each route file is a function that receives a `Router`:

[Session](struct.Session.md)  
The current request’s session. Clones share the same session.

[StatusCode](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.StatusCode.html)  
An HTTP status code (`status-code` in RFC 9110 et al.).

[Valid](struct.Valid.md)  
Request input decoded and validated before the handler runs.

<a id="traits"></a>

## Traits

[Authorizable](trait.Authorizable.md)  
A type whose abilities [policies](../auth/attr.policy.md "attr laravel::auth::policy") check, such as your user type.

[Dates](trait.Dates.md)  
Everyday date checks, arithmetic, differences, and formatting, as methods on [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"), [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"), and [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date").

[ErrorContext](trait.ErrorContext.md)  
Attaches developer-facing context to a fallible operation while keeping the original error’s type and caller location.

[HasFeatures](trait.HasFeatures.md)  
A type that features are checked for, such as a user or a team.

[IntoResponse](trait.IntoResponse.md)  
A value that a handler can return, such as a string, `Json`, a tuple with a status code or headers, a view, a redirect, or a `laravel::Result` of any of these. `into_response` turns the value into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"), and the cookie and header methods turn it into a `Response` as they add to it.

[OrAbort](trait.OrAbort.md)  
Converts a missing value into an HTTP error.

[Str](trait.Str.md)  
String helpers for every `str`, such as case conversions, slugs, substrings, shortening, padding, and plurals.

[ToSpan](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html)  
A trait for enabling concise literals for creating [`Span`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html "struct laravel::time::Span") values.

<a id="functions"></a>

## Functions

[view](fn.view.md)  
A view to render with some data, returned from a handler or rendered with [`View::render`](../view/struct.View.md#method.render "method laravel::view::View::render").

<a id="derives"></a>

## Derive Macros

[Enum](derive.Enum.md)  
Derive support for a fieldless enum as a model column, a form field, and a query value.

[Newtype](derive.Newtype.md)  
Derive support for a struct with one field, such as `struct Email(String)`, as the value of its field.
