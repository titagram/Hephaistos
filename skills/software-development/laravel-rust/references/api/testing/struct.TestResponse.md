> Laravel Rust 0.1.4 · `laravel::testing::TestResponse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestResponse.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#79)

[laravel](../index.md)::[testing](index.md)

# Struct TestResponse 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#79)

``` rust
pub struct TestResponse { /* private fields */ }
```

The application’s response to a [`TestRequest`](struct.TestRequest.md "struct laravel::testing::TestRequest"), with assertions.

Each assertion returns the response, so assertions chain. Because assertions borrow the response, you may bind it to a variable and still read its body or send its cookies afterward:

``` rust
use laravel::testing::MakesHttpRequests;

let response = app.post("/cart").form([("item", "1")]).await;

response.assert_redirect_to("/cart").assert_session_has("cart.0", 1);

app.get("/cart").with_cookies_from(&response).await.assert_see("1 item");
```

<a id="panics"></a>

## [§](#panics)Panics

Dropping a response whose body failed part way through, as a stream that returns an error does, panics unless the test asserted the failure with [`assert_body_failed`](#method.assert_body_failed "method laravel::testing::TestResponse::assert_body_failed").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestResponse"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#104)

### `impl TestResponse`

<a id="method.status"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#106)

#### `pub const fn status(&self) -> StatusCode`

The response’s status code.

<a id="method.headers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#111)

#### `pub const fn headers(&self) -> &HeaderMap`

The response’s headers.

<a id="method.header"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#117)

#### `pub fn header(&self, name: &str) -> Option<&str>`

A header’s value, or `None` when the header is missing or its value isn’t visible ASCII text.

<a id="method.cookie"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#135)

#### `pub fn cookie(&self, name: &str) -> Option<String>`

The value of a cookie that the response sets, as the application gave it.

An encrypted cookie’s value is decrypted, so you can send it back with [`TestRequest::cookie`](struct.TestRequest.md#method.cookie "method laravel::testing::TestRequest::cookie"). Returns `None` when the response doesn’t set the cookie.

``` rust
let theme = app.post("/theme").await.cookie("theme").unwrap();

app.get("/").cookie("theme", &theme).await.assert_see(&theme);
```

<a id="method.assert_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#187)

#### `pub fn assert_cookie(&self, name: &str, expected: &str) -> &Self`

Assert the value of a cookie that the response sets, as the application gave it.

The assertion decrypts an encrypted cookie before it compares the value.

``` rust
app.post("/theme").await.assert_cookie("theme", "dark");
```

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the assertion fails.

<a id="method.assert_cookie_expired"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#215)

#### `pub fn assert_cookie_expired(&self, name: &str) -> &Self`

Assert that the response removes a cookie, as [`Response::without_cookie`](../http/struct.Response.md#method.without_cookie "method laravel::http::Response::without_cookie") does.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the assertion fails.

<a id="method.assert_cookie_present"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#236)

#### `pub fn assert_cookie_present(&self, name: &str) -> &Self`

Assert that the response sets a cookie to any value, and doesn’t remove it.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the assertion fails.

<a id="method.assert_cookie_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#261)

#### `pub fn assert_cookie_missing(&self, name: &str) -> &Self`

Assert that the response doesn’t set a cookie.

Removing a cookie also sets it, with an expired date, so this assertion fails for a response that removes the cookie. To check a removal, use [`assert_cookie_expired`](#method.assert_cookie_expired "method laravel::testing::TestResponse::assert_cookie_expired").

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the assertion fails.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#283)

#### `pub fn text(&self) -> String`

The response’s body as text, with invalid UTF-8 replaced by `�`.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#293)

#### `pub fn json(&self) -> Value`

The response’s body as JSON.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the body isn’t JSON.

<a id="method.assert_status"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#306)

#### `pub fn assert_status(&self, expected: impl IntoStatusCode) -> &Self`

Assert the status code, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode").

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the assertion fails, or the number isn’t a status code.

<a id="method.assert_ok"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_ok(&self) -> &Self`

Assert a `200 OK`.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the assertion fails.

<a id="method.assert_created"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_created(&self) -> &Self`

Assert a `201 Created`.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when the assertion fails.

<a id="method.assert_accepted"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_accepted(&self) -> &Self`

Assert a `202 Accepted`.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when the assertion fails.

<a id="method.assert_moved_permanently"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_moved_permanently(&self) -> &Self`

Assert a `301 Moved Permanently`.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when the assertion fails.

<a id="method.assert_found"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_found(&self) -> &Self`

Assert a `302 Found`, the status of [`Redirect::to`](../http/struct.Redirect.md#method.to "associated function laravel::http::Redirect::to").

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics when the assertion fails.

<a id="method.assert_not_modified"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_not_modified(&self) -> &Self`

Assert a `304 Not Modified`.

<a id="panics-12"></a>

##### [§](#panics-12)Panics

Panics when the assertion fails.

<a id="method.assert_temporary_redirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_temporary_redirect(&self) -> &Self`

Assert a `307 Temporary Redirect`.

<a id="panics-13"></a>

##### [§](#panics-13)Panics

Panics when the assertion fails.

<a id="method.assert_permanent_redirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_permanent_redirect(&self) -> &Self`

Assert a `308 Permanent Redirect`.

<a id="panics-14"></a>

##### [§](#panics-14)Panics

Panics when the assertion fails.

<a id="method.assert_bad_request"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_bad_request(&self) -> &Self`

Assert a `400 Bad Request`.

<a id="panics-15"></a>

##### [§](#panics-15)Panics

Panics when the assertion fails.

<a id="method.assert_unauthorized"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_unauthorized(&self) -> &Self`

Assert a `401 Unauthorized`.

<a id="panics-16"></a>

##### [§](#panics-16)Panics

Panics when the assertion fails.

<a id="method.assert_payment_required"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_payment_required(&self) -> &Self`

Assert a `402 Payment Required`.

<a id="panics-17"></a>

##### [§](#panics-17)Panics

Panics when the assertion fails.

<a id="method.assert_forbidden"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_forbidden(&self) -> &Self`

Assert a `403 Forbidden`.

<a id="panics-18"></a>

##### [§](#panics-18)Panics

Panics when the assertion fails.

<a id="method.assert_not_found"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_not_found(&self) -> &Self`

Assert a `404 Not Found`.

<a id="panics-19"></a>

##### [§](#panics-19)Panics

Panics when the assertion fails.

<a id="method.assert_method_not_allowed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_method_not_allowed(&self) -> &Self`

Assert a `405 Method Not Allowed`.

<a id="panics-20"></a>

##### [§](#panics-20)Panics

Panics when the assertion fails.

<a id="method.assert_not_acceptable"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_not_acceptable(&self) -> &Self`

Assert a `406 Not Acceptable`.

<a id="panics-21"></a>

##### [§](#panics-21)Panics

Panics when the assertion fails.

<a id="method.assert_request_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_request_timeout(&self) -> &Self`

Assert a `408 Request Timeout`.

<a id="panics-22"></a>

##### [§](#panics-22)Panics

Panics when the assertion fails.

<a id="method.assert_conflict"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_conflict(&self) -> &Self`

Assert a `409 Conflict`.

<a id="panics-23"></a>

##### [§](#panics-23)Panics

Panics when the assertion fails.

<a id="method.assert_gone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_gone(&self) -> &Self`

Assert a `410 Gone`.

<a id="panics-24"></a>

##### [§](#panics-24)Panics

Panics when the assertion fails.

<a id="method.assert_unsupported_media_type"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_unsupported_media_type(&self) -> &Self`

Assert a `415 Unsupported Media Type`.

<a id="panics-25"></a>

##### [§](#panics-25)Panics

Panics when the assertion fails.

<a id="method.assert_unprocessable"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_unprocessable(&self) -> &Self`

Assert a `422 Unprocessable Content`.

<a id="panics-26"></a>

##### [§](#panics-26)Panics

Panics when the assertion fails.

<a id="method.assert_failed_dependency"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_failed_dependency(&self) -> &Self`

Assert a `424 Failed Dependency`.

<a id="panics-27"></a>

##### [§](#panics-27)Panics

Panics when the assertion fails.

<a id="method.assert_too_many_requests"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_too_many_requests(&self) -> &Self`

Assert a `429 Too Many Requests`.

<a id="panics-28"></a>

##### [§](#panics-28)Panics

Panics when the assertion fails.

<a id="method.assert_internal_server_error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_internal_server_error(&self) -> &Self`

Assert a `500 Internal Server Error`.

<a id="panics-29"></a>

##### [§](#panics-29)Panics

Panics when the assertion fails.

<a id="method.assert_service_unavailable"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#318)

#### `pub fn assert_service_unavailable(&self) -> &Self`

Assert a `503 Service Unavailable`.

<a id="panics-30"></a>

##### [§](#panics-30)Panics

Panics when the assertion fails.

<a id="method.assert_no_content"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#375)

#### `pub fn assert_no_content(&self) -> &Self`

Assert a `204 No Content` with an empty body.

<a id="panics-31"></a>

##### [§](#panics-31)Panics

Panics when the assertion fails.

<a id="method.assert_successful"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#391)

#### `pub fn assert_successful(&self) -> &Self`

Assert a successful status, which is any `2xx` status.

<a id="panics-32"></a>

##### [§](#panics-32)Panics

Panics when the assertion fails.

<a id="method.assert_client_error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#401)

#### `pub fn assert_client_error(&self) -> &Self`

Assert a client error, which is any `4xx` status.

<a id="panics-33"></a>

##### [§](#panics-33)Panics

Panics when the assertion fails.

<a id="method.assert_server_error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#414)

#### `pub fn assert_server_error(&self) -> &Self`

Assert a server error, which is any `5xx` status.

To assert only a `500`, use [`assert_internal_server_error`](#method.assert_internal_server_error "method laravel::testing::TestResponse::assert_internal_server_error").

<a id="panics-34"></a>

##### [§](#panics-34)Panics

Panics when the assertion fails.

<a id="method.assert_redirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#435)

#### `pub fn assert_redirect(&self) -> &Self`

Assert a redirect, which is a `3xx` status with a `location` header.

<a id="panics-35"></a>

##### [§](#panics-35)Panics

Panics when the assertion fails.

<a id="method.assert_redirect_to"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#455)

#### `pub fn assert_redirect_to(&self, expected: impl AsRef<str>) -> &Self`

Assert a redirect to the given path or URL.

A path resolves against the request’s scheme and host, as the application saw them, so a redirect to another host doesn’t match it. URLs match however they’re written, so a redirect to `http://localhost` matches `/` when the request went to `localhost`.

<a id="panics-36"></a>

##### [§](#panics-36)Panics

Panics when the assertion fails.

<a id="method.assert_redirect_to_route"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#483)

#### `pub fn assert_redirect_to_route<H, T>( &self, handler: H, parameters: impl RouteParams, ) -> &Self`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>,

Assert a redirect to the URL of the route that `handler` handles, filled in with `parameters`.

The URLs compare as they do in [`assert_redirect_to`](#method.assert_redirect_to "method laravel::testing::TestResponse::assert_redirect_to").

<a id="panics-37"></a>

##### [§](#panics-37)Panics

Panics when the assertion fails, or the route’s URL can’t be built, such as when the handler doesn’t handle exactly one route.

<a id="method.assert_redirect_contains"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#508)

#### `pub fn assert_redirect_contains(&self, text: &str) -> &Self`

Assert a redirect whose `location` contains the text, such as a query parameter.

<a id="panics-38"></a>

##### [§](#panics-38)Panics

Panics when the assertion fails.

<a id="method.assert_redirect_back"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#542)

#### `pub fn assert_redirect_back(&self) -> &Self`

Assert a redirect back to the page the request came from, as [`Redirect::back`](../http/struct.Redirect.md#method.back "associated function laravel::http::Redirect::back") returns.

Send the request [`from`](struct.TestRequest.md#method.from "method laravel::testing::TestRequest::from") that page, so the assertion knows which page to expect.

``` rust
app.post("/profile")
    .from("/profile/edit")
    .form([("email", "not-an-email")])
    .await
    .assert_redirect_back()
    .assert_invalid(&["email"]);
```

<a id="panics-39"></a>

##### [§](#panics-39)Panics

Panics when the assertion fails, or the request has no `Referer` header.

<a id="method.assert_redirect_back_with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#561)

#### `pub fn assert_redirect_back_with_errors(&self, fields: &[&str]) -> &Self`

Assert a redirect back, as [`assert_redirect_back`](#method.assert_redirect_back "method laravel::testing::TestResponse::assert_redirect_back") does, and a validation error in the session for each field, as [`assert_invalid`](#method.assert_invalid "method laravel::testing::TestResponse::assert_invalid") does.

<a id="panics-40"></a>

##### [§](#panics-40)Panics

Panics when the assertion fails, or the request has no `Referer` header.

<a id="method.assert_redirect_back_without_errors"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#572)

#### `pub fn assert_redirect_back_without_errors(&self) -> &Self`

Assert a redirect back, as [`assert_redirect_back`](#method.assert_redirect_back "method laravel::testing::TestResponse::assert_redirect_back") does, with no validation errors in the session.

<a id="panics-41"></a>

##### [§](#panics-41)Panics

Panics when the assertion fails, or the request has no `Referer` header.

<a id="method.assert_redirect_to_signed_route"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#589)

#### `pub fn assert_redirect_to_signed_route<H, T>( &self, handler: H, parameters: impl RouteParams, ) -> &Self`

where H: [RouteHandler](../routing/trait.RouteHandler.md)\<T\>,

Assert a redirect to a [signed URL](../url/fn.signed_route.md "fn laravel::url::signed_route") of the route that `handler` handles, filled in with `parameters`.

The signature must be valid. A [temporary](../url/fn.temporary_signed_route.md "fn laravel::url::temporary_signed_route") URL must also be unexpired. The URLs compare as they do in [`assert_redirect_to`](#method.assert_redirect_to "method laravel::testing::TestResponse::assert_redirect_to"), ignoring the `expires` and `signature` parameters.

<a id="panics-42"></a>

##### [§](#panics-42)Panics

Panics when the assertion fails, or the route’s URL can’t be built, such as when the handler doesn’t handle exactly one route.

<a id="method.assert_header"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#658)

#### `pub fn assert_header(&self, name: &str, expected: &str) -> &Self`

Assert a header’s value.

<a id="panics-43"></a>

##### [§](#panics-43)Panics

Panics when the assertion fails.

<a id="method.assert_header_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#675)

#### `pub fn assert_header_missing(&self, name: &str) -> &Self`

Assert that a header is missing.

<a id="panics-44"></a>

##### [§](#panics-44)Panics

Panics when the assertion fails.

<a id="method.assert_header_present"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#688)

#### `pub fn assert_header_present(&self, name: &str) -> &Self`

Assert that the response has a header with any value.

<a id="panics-45"></a>

##### [§](#panics-45)Panics

Panics when the assertion fails.

<a id="method.assert_header_contains"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#704)

#### `pub fn assert_header_contains(&self, name: &str, text: &str) -> &Self`

Assert that a header’s value contains the text, such as `charset=utf-8` in a `content-type`.

<a id="panics-46"></a>

##### [§](#panics-46)Panics

Panics when the assertion fails.

<a id="method.assert_download"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#730)

#### `pub fn assert_download(&self, name: &str) -> &Self`

Assert that the response is a download of a file with this name, as [`File::download`](../http/struct.File.md#method.download "associated function laravel::http::File::download") and [`Download`](../http/struct.Download.md "struct laravel::http::Download") send.

``` rust
app.get("/invoices/1/download").await.assert_ok().assert_download("invoice-1.pdf");
```

<a id="panics-47"></a>

##### [§](#panics-47)Panics

Panics when the assertion fails.

<a id="method.assert_see"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#757)

#### `pub fn assert_see(&self, text: &str) -> &Self`

Assert that the body contains the text.

The text matches either escaped for HTML, as a view prints a value, or as written, as in a template’s own text. For example, `assert_see("O'Reilly")` matches both `O&#039;Reilly` and `O'Reilly`. To match markup exactly, use [`assert_see_html`](#method.assert_see_html "method laravel::testing::TestResponse::assert_see_html").

<a id="panics-48"></a>

##### [§](#panics-48)Panics

Panics when the assertion fails.

<a id="method.assert_see_html"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#772)

#### `pub fn assert_see_html(&self, markup: &str) -> &Self`

Assert that the body contains the markup, exactly as written.

<a id="panics-49"></a>

##### [§](#panics-49)Panics

Panics when the assertion fails.

<a id="method.assert_see_in_order"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#790)

#### `pub fn assert_see_in_order(&self, texts: &[&str]) -> &Self`

Assert that the body contains the texts in the given order, such as the items of a list sorted by date.

Each text matches escaped or as written, as it does with [`assert_see`](#method.assert_see "method laravel::testing::TestResponse::assert_see").

<a id="panics-50"></a>

##### [§](#panics-50)Panics

Panics when the assertion fails.

<a id="method.assert_dont_see"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#813)

#### `pub fn assert_dont_see(&self, text: &str) -> &Self`

Assert that the body doesn’t contain the text, either escaped for HTML or as written.

The text matches as it does with [`assert_see`](#method.assert_see "method laravel::testing::TestResponse::assert_see").

<a id="panics-51"></a>

##### [§](#panics-51)Panics

Panics when the assertion fails.

<a id="method.assert_dont_see_html"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#828)

#### `pub fn assert_dont_see_html(&self, markup: &str) -> &Self`

Assert that the body doesn’t contain the markup, exactly as written.

<a id="panics-52"></a>

##### [§](#panics-52)Panics

Panics when the assertion fails.

<a id="method.assert_json"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#857)

#### `pub fn assert_json(&self, expected: impl Serialize) -> &Self`

Assert that the JSON body contains the given JSON.

Objects in the body may have keys that the expected JSON doesn’t mention. Lists match item by item from the first, so a list in the body may have more items after the expected ones.

``` rust
// The first users are Taylor and Abigail, in that order, with any other fields...
app.get("/api/users")
    .await
    .assert_json(serde_json::json!({ "data": [{ "name": "Taylor" }, { "name": "Abigail" }] }));
```

<a id="panics-53"></a>

##### [§](#panics-53)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_exact_json"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#870)

#### `pub fn assert_exact_json(&self, expected: impl Serialize) -> &Self`

Assert that the JSON body is exactly the given JSON.

The body may have no other keys or items, and its lists must have their items in the same order. Object keys may be in any order.

<a id="panics-54"></a>

##### [§](#panics-54)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_similar_json"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#882)

#### `pub fn assert_similar_json(&self, expected: impl Serialize) -> &Self`

Assert that the JSON body is the given JSON, with list items in any order.

The body may have no other keys or items.

<a id="panics-55"></a>

##### [§](#panics-55)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_count"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#923)

#### `pub fn assert_json_count(&self, count: usize) -> &Self`

Assert how many items the JSON body’s top-level array or object has.

To count the items of an array or object at a path, use [`assert_json_count_at`](#method.assert_json_count_at "method laravel::testing::TestResponse::assert_json_count_at").

``` rust
app.get("/api/users").await.assert_json_count(3);
```

<a id="panics-56"></a>

##### [§](#panics-56)Panics

Panics when the body isn’t JSON, isn’t an array or object, or has another number of items.

<a id="method.assert_json_count_at"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#941)

#### `pub fn assert_json_count_at(&self, path: &str, count: usize) -> &Self`

Assert how many items the array or object at a dot-notation path of the JSON body has.

``` rust
app.get("/api/users").await.assert_json_count_at("data", 3);
```

<a id="panics-57"></a>

##### [§](#panics-57)Panics

Panics when the body isn’t JSON, or the value at the path is missing, isn’t an array or object, or has another number of items.

<a id="method.assert_json_path"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#971)

#### `pub fn assert_json_path(&self, path: &str, expected: impl Serialize) -> &Self`

Assert the value at a dot-notation path of the JSON body.

<a id="panics-58"></a>

##### [§](#panics-58)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_path_where"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1008)

#### `pub fn assert_json_path_where<T: DeserializeOwned>( &self, path: &str, check: impl FnOnce(T) -> bool, ) -> &Self`

Assert that the value at a dot-notation path of the JSON body reads as a `T` that passes the check.

Name the type in the closure, as in `|total: u64| total > 10`.

``` rust
app.get("/api/users")
    .await
    .assert_json_path_where("meta.total", |total: u64| total > 10)
    .assert_json_path_where("data.0.email", |email: String| email.ends_with("@laravel.com"));
```

<a id="panics-59"></a>

##### [§](#panics-59)Panics

Panics when the body isn’t JSON, or the value is missing, doesn’t read as a `T`, or fails the check.

<a id="method.assert_json_missing_path"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1022)

#### `pub fn assert_json_missing_path(&self, path: &str) -> &Self`

Assert that the JSON body has no value at a dot-notation path.

A `null` counts as a value, so this assertion fails for a path that holds `null`.

<a id="panics-60"></a>

##### [§](#panics-60)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_fragment"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1051)

#### `pub fn assert_json_fragment(&self, fragment: impl Serialize) -> &Self`

Assert that the given JSON appears anywhere in the JSON body.

The assertion passes when some object or list in the body contains the given JSON, as [`assert_json`](#method.assert_json "method laravel::testing::TestResponse::assert_json") matches it.

``` rust
app.get("/api/users")
    .await
    .assert_json_fragment(serde_json::json!({ "name": "Taylor", "role": "admin" }));
```

<a id="panics-61"></a>

##### [§](#panics-61)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1075)

#### `pub fn assert_json_missing(&self, fragment: impl Serialize) -> &Self`

Assert that the given JSON appears nowhere in the JSON body.

This assertion is the opposite of [`assert_json_fragment`](#method.assert_json_fragment "method laravel::testing::TestResponse::assert_json_fragment").

<a id="panics-62"></a>

##### [§](#panics-62)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_structure"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1113)

#### `pub fn assert_json_structure(&self, structure: impl Serialize) -> &Self`

Assert that the JSON body has the keys that a structure names, whatever their values.

In the structure, a list names keys, and an object names keys along with the structure of their values. The key `*` gives the structure of every item of a list or object:

``` rust
app.get("/api/users")
    .await
    .assert_json_structure(serde_json::json!({
        "data": { "*": ["id", "name", { "team": ["id", "name"] }] },
        "meta": ["total"],
    }));
```

<a id="panics-63"></a>

##### [§](#panics-63)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_exact_json_structure"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1125)

#### `pub fn assert_exact_json_structure(&self, structure: impl Serialize) -> &Self`

Assert that the JSON body has exactly the keys that a structure names, and no others.

The structure works as it does in [`assert_json_structure`](#method.assert_json_structure "method laravel::testing::TestResponse::assert_json_structure").

<a id="panics-64"></a>

##### [§](#panics-64)Panics

Panics when the assertion fails, or the body isn’t JSON.

<a id="method.assert_json_matches"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1169)

#### `pub fn assert_json_matches( &self, assertions: impl for<'a> FnOnce(&'a AssertableJson) -> &'a AssertableJson, ) -> &Self`

Assert on the JSON body with [`AssertableJson`](struct.AssertableJson.md "struct laravel::testing::AssertableJson")’s methods, in a closure.

The closure must assert on every key or item at the top level, or call [`etc`](struct.AssertableJson.md#method.etc "method laravel::testing::AssertableJson::etc") to allow the keys it doesn’t check. Without `etc`, the test fails when the response gains a key that the test doesn’t expect, such as a password hash.

``` rust
app.get("/api/users/1").await.assert_json_matches(|json| {
    json.equals("id", 1)
        .equals("name", "Taylor")
        .missing("password")
        .scope("team", |team| team.has("id").etc())
});
```

<a id="panics-65"></a>

##### [§](#panics-65)Panics

Panics when the body isn’t JSON, or an assertion fails.

<a id="method.assert_inertia"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1242)

#### `pub fn assert_inertia(&self) -> AssertablePage`

Assert that the response is an Inertia page, and return the page for assertions on its component and props.

When the application has a `resources/js/pages` directory, asserting the page’s [`component`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.AssertablePage.html#method.component "method laravel::inertia::AssertablePage::component") also asserts that the component has a page file there.

``` rust
app.get("/").await.assert_inertia().component("Welcome").has("name");
```

The page can [reload](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.AssertablePage.html#method.reload "method laravel::inertia::AssertablePage::reload") itself with an Inertia visit. The visit sends this request’s headers, cookies, [user](struct.TestRequest.md#method.acting_as "method laravel::testing::TestRequest::acting_as"), and IP address, plus the cookies that this response set:

``` rust
app.get("/posts/1")
    .await
    .assert_inertia()
    .missing("reviews")
    .reload_only(&["reviews"])
    .await
    .has_count("reviews", 3);
```

<a id="panics-66"></a>

##### [§](#panics-66)Panics

Panics when the response doesn’t contain an Inertia page.

<a id="method.assert_head"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1306)

#### `pub fn assert_head(&self) -> AssertableHead`

Read the response’s head for assertions on its tags.

The head is the `<head>` of an HTML document, or the head prop of an Inertia visit’s page, so the same assertions work for both kinds of response.

``` rust
app.get("/posts/1")
    .await
    .assert_head()
    .title("Hello World · Laravel")
    .meta("og:title", "Hello World · Laravel")
    .link("canonical", "http://localhost/posts/1")
    .missing("robots");
```

<a id="panics-67"></a>

##### [§](#panics-67)Panics

Panics when the response is neither an HTML document nor an Inertia page, or when an Inertia visit’s page has no head prop.

<a id="method.assert_view_is"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1342)

#### `pub fn assert_view_is(&self, name: &str) -> &Self`

Assert that the response is the view with this name.

<a id="panics-68"></a>

##### [§](#panics-68)Panics

Panics when the assertion fails.

<a id="method.assert_view_has"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1364)

#### `pub fn assert_view_has(&self, name: &str, expected: impl Serialize) -> &Self`

Assert a value of the view’s own data, by dot-notation key, such as `ticket.subject`.

The assertion checks the data given to this view, not the data shared with every view.

<a id="panics-69"></a>

##### [§](#panics-69)Panics

Panics when the assertion fails.

<a id="method.assert_view_present"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1374)

#### `pub fn assert_view_present(&self, name: &str) -> &Self`

Assert that the view’s own data has a value of any kind at this dot-notation key.

<a id="panics-70"></a>

##### [§](#panics-70)Panics

Panics when the assertion fails.

<a id="method.assert_view_where"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1391)

#### `pub fn assert_view_where<T: DeserializeOwned>( &self, name: &str, check: impl FnOnce(T) -> bool, ) -> &Self`

Assert that a value of the view’s own data reads as a `T` that passes the check.

Name the type in the closure, as in `|posts: Vec<Post>| posts.len() == 3`.

<a id="panics-71"></a>

##### [§](#panics-71)Panics

Panics when the value is missing, doesn’t read as a `T`, or fails the check.

<a id="method.assert_view_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1402)

#### `pub fn assert_view_missing(&self, name: &str) -> &Self`

Assert that the view’s own data has no value at this dot-notation key.

<a id="panics-72"></a>

##### [§](#panics-72)Panics

Panics when the assertion fails.

<a id="method.assert_fragment_is"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1418)

#### `pub fn assert_fragment_is(&self, block: &str) -> &Self`

Assert that the view rendered only this block, as with [`View::fragment`](../view/struct.View.md#method.fragment "method laravel::view::View::fragment").

<a id="panics-73"></a>

##### [§](#panics-73)Panics

Panics when the assertion fails.

<a id="method.assert_invalid"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1455)

#### `pub fn assert_invalid(&self, fields: &[&str]) -> &Self`

Assert that each field has a validation error, in the JSON body’s `errors` or the session’s `default` form.

An empty list asserts that at least one field has an error. Field names are error keys as written, such as `items.0.name`, not patterns. For a [named form](../validation/struct.InvalidInput.md#method.for_form "method laravel::validation::InvalidInput::for_form"), use [`assert_invalid_in`](#method.assert_invalid_in "method laravel::testing::TestResponse::assert_invalid_in").

``` rust
app.post("/users")
    .form([("email", "not-an-email")])
    .await
    .assert_invalid(&["email", "name"])
    .assert_valid(&["password_confirmation"]);
```

<a id="panics-74"></a>

##### [§](#panics-74)Panics

Panics when the response has no validation errors, or a named field has none.

<a id="method.assert_invalid_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1484)

#### `pub fn assert_invalid_in(&self, form: &str, fields: &[&str]) -> &Self`

Assert validation errors in the session for the named [form](../validation/struct.InvalidInput.md#method.for_form "method laravel::validation::InvalidInput::for_form").

The fields work as they do with [`assert_invalid`](#method.assert_invalid "method laravel::testing::TestResponse::assert_invalid").

``` rust
app.post("/login").await.assert_invalid_in("login", &["email"]);
```

<a id="panics-75"></a>

##### [§](#panics-75)Panics

Panics when the route has no session, the form has no errors, or a named field has none.

<a id="method.assert_invalid_messages"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1527)

#### `pub fn assert_invalid_messages(&self, expected: &[(&str, &str)]) -> &Self`

Assert that each field has a validation error that contains the given text, in the JSON body or the session’s `default` form.

The text may be part of the error message.

``` rust
app.post("/users")
    .await
    .assert_invalid_messages(&[("email", "required"), ("password", "at least 8")]);
```

<a id="panics-76"></a>

##### [§](#panics-76)Panics

Panics when a field has no errors, or has no error that contains its text.

<a id="method.assert_valid"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1556)

#### `pub fn assert_valid(&self, fields: &[&str]) -> &Self`

Assert that none of the fields has a validation error, in the JSON body or the session’s `default` form.

An empty list asserts that no field has an error.

<a id="panics-77"></a>

##### [§](#panics-77)Panics

Panics when a checked field has a validation error.

<a id="method.session"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1600)

#### `pub fn session(&self, key: &str) -> Option<&Value>`

A session value by dot-notation key, as the request left the session.

The values include those the request flashed for the next request. Returns `None` when the key is missing or the route has no session.

<a id="method.assert_session_has"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1614)

#### `pub fn assert_session_has(&self, key: &str, expected: impl Serialize) -> &Self`

Assert a session value by dot-notation key, as the request left the session.

Values flashed for the next request, such as a redirect’s status message, also match.

<a id="panics-78"></a>

##### [§](#panics-78)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_session_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1625)

#### `pub fn assert_session_missing(&self, key: &str) -> &Self`

Assert that the session has no value for a key, or has `null` for it.

<a id="panics-79"></a>

##### [§](#panics-79)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_session_present"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1646)

#### `pub fn assert_session_present(&self, key: &str) -> &Self`

Assert that the session has a value of any kind for a key, as the request left the session.

Values flashed for the next request also match.

<a id="panics-80"></a>

##### [§](#panics-80)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_session_where"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1665)

#### `pub fn assert_session_where<T: DeserializeOwned>( &self, key: &str, check: impl FnOnce(T) -> bool, ) -> &Self`

Assert that a session value reads as a `T` that passes the check.

Name the type in the closure, as in `|cart: Vec<u64>| cart.contains(&7)`.

<a id="panics-81"></a>

##### [§](#panics-81)Panics

Panics when the route has no session, or the value is missing, doesn’t read as a `T`, or fails the check.

<a id="method.assert_session_has_input"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1692)

#### `pub fn assert_session_has_input( &self, path: &str, expected: impl Serialize, ) -> &Self`

Assert the old input that the response flashed for the next page, by dot-notation path.

The next page reads this input with [`old`](../http/struct.Request.md#method.old "method laravel::http::Request::old"). [`Redirect::with_input`](../http/struct.Redirect.md#method.with_input "method laravel::http::Redirect::with_input") and failed validation both flash it.

``` rust
app.post("/sign-up")
    .form([("email", "taylor@laravel.com"), ("password", "short")])
    .await
    .assert_session_has_input("email", "taylor@laravel.com")
    .assert_session_missing_input("password");
```

<a id="panics-82"></a>

##### [§](#panics-82)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_session_missing_input"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1708)

#### `pub fn assert_session_missing_input(&self, path: &str) -> &Self`

Assert that the response flashed no old input at this dot-notation path, such as for a password field.

<a id="panics-83"></a>

##### [§](#panics-83)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_authenticated"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1741)

#### `pub fn assert_authenticated(&self) -> &Self`

Assert that a user is logged in to the session after the request, such as after a login form.

The assertion reads the session that the request left. A request sent [`acting_as`](struct.TestRequest.md#method.acting_as "method laravel::testing::TestRequest::acting_as") a user doesn’t log the user in to the session, so the assertion fails for that request unless the handler logged the user in.

``` rust
app.post("/login")
    .form([("email", "taylor@laravel.com"), ("password", "password")])
    .await
    .assert_redirect_to("/dashboard")
    .assert_authenticated();
```

<a id="panics-84"></a>

##### [§](#panics-84)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_guest"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1758)

#### `pub fn assert_guest(&self) -> &Self`

Assert that no user is logged in to the session after the request, such as after logging out or a failed login.

<a id="panics-85"></a>

##### [§](#panics-85)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.assert_authenticated_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1776)

#### `pub fn assert_authenticated_as<U: Authenticatable>(&self, user: &U) -> &Self`

Assert that this user is logged in to the session after the request, by their [`auth_id`](../auth/trait.Authenticatable.md#tymethod.auth_id "method laravel::auth::Authenticatable::auth_id").

<a id="panics-86"></a>

##### [§](#panics-86)Panics

Panics when the assertion fails, or the route has no session.

<a id="method.view_data"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1806)

#### `pub fn view_data(&self, name: &str) -> Option<&Value>`

A value of the view’s own data by dot-notation key, such as `ticket.subject` or `tickets.0.id`.

Returns `None` when the response isn’t a view, or the view didn’t receive the value.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1824)

#### `pub fn error(&self) -> Option<&Error>`

The error the application handled while responding, if any.

This is the error itself, not the page that the application rendered for it.

``` rust
let response = app.post("/checkout").await;

let message = response.error().map(ToString::to_string);
```

<a id="method.assert_error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1848)

#### `pub fn assert_error<E>(&self) -> &Self`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that the application rendered the response for an error of the given type.

The error may also be wrapped in context or kept as another error’s `#[source]`.

``` rust
app.post("/checkout").await.assert_status(402).assert_error::<PaymentFailed>();
```

<a id="panics-87"></a>

##### [§](#panics-87)Panics

Panics when the response has no error, or an error of another type.

<a id="method.assert_error_where"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1877)

#### `pub fn assert_error_where<E>(&self, check: impl FnOnce(&E) -> bool) -> &Self`

where E: [Error](https://doc.rust-lang.org/nightly/core/error/trait.Error.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that the application rendered the response for an error of the given type that passes a check, such as a check on its fields.

``` rust
app.post("/checkout")
    .await
    .assert_error_where(|error: &PaymentFailed| error.reason == "insufficient funds");
```

<a id="panics-88"></a>

##### [§](#panics-88)Panics

Panics when the response has no error, has an error of another type, or has an error that fails the check.

<a id="method.assert_reported"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1920)

#### `pub fn assert_reported<E: Error + Send + Sync + 'static>(&self) -> &Self`

Assert that the application reported an error of the given type, which means it logged the error and passed it to the application’s reporters.

The error may have failed the request, or the application may have passed it to [`report`](../fn.report.md "fn laravel::report"). As with [`assert_error`](#method.assert_error "method laravel::testing::TestResponse::assert_error"), the error may be kept as another error’s `#[source]`.

<a id="panics-89"></a>

##### [§](#panics-89)Panics

Panics when the assertion fails.

<a id="method.assert_not_reported"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1941)

#### `pub fn assert_not_reported<E: Error + Send + Sync + 'static>(&self) -> &Self`

Assert that the application reported no error of the given type, such as an error it handles as an expected outcome.

The application may have reported errors of other types.

<a id="panics-90"></a>

##### [§](#panics-90)Panics

Panics when the assertion fails.

<a id="method.assert_nothing_reported"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1958)

#### `pub fn assert_nothing_reported(&self) -> &Self`

Assert that the application reported no errors.

<a id="panics-91"></a>

##### [§](#panics-91)Panics

Panics when the assertion fails.

<a id="method.assert_body_failed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#1988)

#### `pub fn assert_body_failed(&self) -> &Self`

Assert that the body failed part way through, as a stream that returns an error does.

The client received the status, the headers, and the start of the body, which [`text`](#method.text "method laravel::testing::TestResponse::text") returns, and then the response broke off.

``` rust
let response = app.get("/export").await;

response.assert_ok().assert_body_failed();
assert_eq!(response.text(), "id,name\n");
```

Without this assertion, a body that fails part way through fails the test.

<a id="panics-92"></a>

##### [§](#panics-92)Panics

Panics when the body didn’t fail.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestResponse"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#78)

### `impl Debug for TestResponse`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#78)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Drop-for-TestResponse"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#2073)

### `impl Drop for TestResponse`

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/response.rs#2074)

#### `fn drop(&mut self)`

Executes the destructor for this type. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop)

<a id="method.pin_drop"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/ops/drop.rs.html#267)

#### `fn pin_drop(self: Pin<&mut Self>)`

🔬This is a nightly-only experimental API. (`pin_ergonomics`)

Execute the destructor for this type, but different to [`Drop::drop`](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop "method core::ops::drop::Drop::drop"), it requires `self` to be pinned. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.pin_drop)
