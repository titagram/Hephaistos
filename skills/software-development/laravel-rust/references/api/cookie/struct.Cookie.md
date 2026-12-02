> Laravel Rust 0.1.4 · `laravel::cookie::Cookie` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cookie/struct.Cookie.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#27)

[laravel](../index.md)::[cookie](index.md)

# Struct Cookie 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#27)

``` rust
pub struct Cookie(/* private fields */);
```

A cookie with attributes, which you send with [`Response::with_cookie`](../http/struct.Response.md#method.with_cookie):

``` rust
use laravel::cookie::Cookie;
use laravel::http::Response;
use laravel::time::ToSpan;

let response = Response::new("Saved")
    .with_cookie(Cookie::new("remember", "1").max_age(30.days()))
    .with_cookie(Cookie::new("theme", "dark").forever().http_only(false));
```

A cookie without a lifetime lasts until the browser closes, and a `("name", "value")` pair converts to such a cookie. The `Path`, `Domain`, `Secure`, and `SameSite` attributes that you don’t set come from the session cookie’s config. Cookies are `HttpOnly` unless you say otherwise. Outside an application, the defaults are `Path=/`, `SameSite=Lax`, and `HttpOnly`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#29)

### `impl Cookie`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#31)

#### `pub fn new(name: impl Into<String>, value: impl Into<String>) -> Cookie`

Creates a cookie with a name and value, which lasts until the browser closes.

<a id="method.max_age"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#39)

#### `pub fn max_age(self, lifetime: impl Into<ZonedDateTimeArithmetic>) -> Cookie`

Keeps the cookie for `lifetime`, such as `30.days()`, by setting its `Max-Age`.

Calendar units count from [`laravel::now()`](../fn.now.md "fn laravel::now") in UTC, or from the system’s time outside an application.

<a id="method.expires"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#48)

#### `pub fn expires(self, at: impl Into<Timestamp>) -> Cookie`

Keeps the cookie until a time, such as a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime") from [`laravel::now()`](../fn.now.md "fn laravel::now"), by setting its `Expires` attribute to the second.

<a id="method.forever"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#55)

#### `pub fn forever(self) -> Cookie`

Keeps the cookie for 400 days, the longest that browsers allow, by setting its `Max-Age`.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#61)

#### `pub fn path(self, path: impl Into<String>) -> Cookie`

Sends the cookie only with requests for `path` and the paths under it.

<a id="method.domain"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#67)

#### `pub fn domain(self, domain: impl Into<String>) -> Cookie`

Sends the cookie to `domain` and its subdomains.

<a id="method.secure"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#77)

#### `pub fn secure(self, secure: bool) -> Cookie`

Sends the cookie only over HTTPS when `secure` is `true`, or over any connection when it’s `false`.

If you don’t call `secure`, the cookie follows the session’s `secure` setting. Without that setting, the cookie is secure when `APP_URL` uses `https`.

<a id="method.http_only"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#84)

#### `pub fn http_only(self, http_only: bool) -> Cookie`

Hides the cookie from JavaScript when `http_only` is `true`, or lets scripts read it when it’s `false`. Cookies are `HttpOnly` by default.

<a id="method.same_site"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#92)

#### `pub fn same_site(self, same_site: SameSite) -> Cookie`

Sets when the browser sends the cookie with requests from other sites.

If you don’t call `same_site`, the cookie follows the session’s `same_site` setting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#25)

### `impl Clone for Cookie`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#25)

#### `fn clone(&self) -> Cookie`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#25)

### `impl Debug for Cookie`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#25)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#98)

### impl\<N, V\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[(N, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for [Cookie](struct.Cookie.md)

where N: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>, V: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#99)

#### `fn from(_: (N, V)) -> Cookie`

Converts to this type from the input type.

<a id="impl-From%3CCookie%3E-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#141)

### `impl From<Cookie> for Removal`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#142)

#### `fn from(cookie: Cookie) -> Removal`

Converts to this type from the input type.

<a id="impl-From%3CRemoval%3E-for-Cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#149)

### `impl From<Removal> for Cookie`

Converts the removal into an expired cookie, which makes the browser delete its copy.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#150)

#### `fn from(removal: Removal) -> Cookie`

Converts to this type from the input type.
