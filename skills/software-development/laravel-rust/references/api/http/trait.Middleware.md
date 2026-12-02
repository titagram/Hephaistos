> Laravel Rust 0.1.4 · `laravel::http::Middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/trait.Middleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#48)

[laravel](../index.md)::[http](index.md)

# Trait Middleware 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#48)

``` rust
pub trait Middleware:
    Send
    + Sync
    + 'static {
    // Required method
    fn handle(
        &self,
        request: Request,
        next: Next,
    ) -> impl Future<Output = Result<Response, Error>> + Send;
}
```

Code that runs around a request’s handler, written as a type.

`handle` receives the request and the rest of the stack as [`Next`](struct.Next.md "struct laravel::http::Next"). It may pass the request on, change the request before passing it on, change the response afterward, or return its own response without calling `next`. When `handle` returns an error, the error handler renders the error as the response.

``` rust
use laravel::http::{Middleware, Next, Request, Response};

struct EnsureJson;

impl Middleware for EnsureJson {
    async fn handle(&self, request: Request, next: Next) -> laravel::Result<Response> {
        laravel::abort_unless(request.wants_json(), 406)?;

        Ok(next.run(request).await)
    }
}
```

You attach middleware by value, so its parameters are fields that the compiler checks, as in `.middleware(`[`Throttle::per_minute(60)`](middleware/struct.Throttle.md#method.per_minute "associated function laravel::http::middleware::Throttle::per_minute")`)`. If your middleware is a single function, [`#[middleware]`](attr.middleware.md "attr laravel::http::middleware") writes this impl for you. To use a tower layer as middleware, wrap it with [`layer`](fn.layer.md "fn laravel::http::layer").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#55)

#### `fn handle( &self, request: Request, next: Next, ) -> impl Future<Output = Result<Response, Error>> + Send`

Handle the request, usually by passing it to `next` and returning its response.

<a id="errors"></a>

##### [§](#errors)Errors

Returning an error skips the rest of the stack, and the error handler renders the error as the response.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Middleware-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#31)

### `impl Middleware for Authenticate`

<a id="impl-Middleware-for-CacheHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cache.rs#163)

### `impl Middleware for CacheHeaders`

<a id="impl-Middleware-for-ConvertEmptyStringsToNull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#125)

### `impl Middleware for ConvertEmptyStringsToNull`

<a id="impl-Middleware-for-EncryptCookies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/cookie/mod.rs#175)

### `impl Middleware for EncryptCookies`

<a id="impl-Middleware-for-HandleCors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#37)

### `impl Middleware for HandleCors`

<a id="impl-Middleware-for-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#137)

### `impl Middleware for PreventRequestForgery`

<a id="impl-Middleware-for-PreventStaleDatabaseReads"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/http/middleware/prevent_stale_database_reads.rs#49)

### `impl Middleware for PreventStaleDatabaseReads`

<a id="impl-Middleware-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#167)

### `impl Middleware for RedirectIfAuthenticated`

<a id="impl-Middleware-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#205)

### `impl Middleware for RequireVerifiedEmail`

<a id="impl-Middleware-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#41)

### `impl Middleware for SecurityHeaders`

<a id="impl-Middleware-for-SpoofMethods"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/spoofing.rs#33)

### `impl Middleware for SpoofMethods`

<a id="impl-Middleware-for-StartSession"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/middleware.rs#59)

### `impl Middleware for StartSession`

<a id="impl-Middleware-for-Throttle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/throttle.rs#215)

### `impl Middleware for Throttle`

<a id="impl-Middleware-for-TrimStrings"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/input.rs#77)

### `impl Middleware for TrimStrings`

<a id="impl-Middleware-for-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#76)

### `impl Middleware for TrustHosts`

<a id="impl-Middleware-for-ValidateSignature"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#56)

### `impl Middleware for ValidateSignature`

<a id="impl-Middleware-for-ValidateSignatureIgnoring"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/middleware.rs#86)

### `impl Middleware for ValidateSignatureIgnoring`

<a id="impl-Middleware-for-RequireFeature%3CF%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#116)

### impl\<F\> [Middleware](trait.Middleware.md) for [RequireFeature](../feature/struct.RequireFeature.md)\<F\>

where F: [Feature](../feature/trait.Feature.md), \<F as [Feature](../feature/trait.Feature.md)\>::[Scope](../feature/trait.Feature.md#associatedtype.Scope): \_\_RequestScope,

<a id="impl-Middleware-for-AuthenticateVia%3CG%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#143)

### impl\<G\> [Middleware](trait.Middleware.md) for [AuthenticateVia](../auth/struct.AuthenticateVia.md)\<G\>

where G: [RequestGuard](../auth/trait.RequestGuard.md),

<a id="impl-Middleware-for-ShareFeatures%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/middleware.rs#200)

### impl\<U\> [Middleware](trait.Middleware.md) for [ShareFeatures](../feature/struct.ShareFeatures.md)\<U\>

where U: [Authenticatable](../auth/trait.Authenticatable.md),
