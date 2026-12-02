> Laravel Rust 0.1.4 · `laravel::http::MiddlewareConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.MiddlewareConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#687)

[laravel](../index.md)::[http](index.md)

# Struct MiddlewareConfig 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#687)

``` rust
pub struct MiddlewareConfig { /* private fields */ }
```

The application’s middleware. The global middleware runs on every request before routing, and the `web` and `api` groups run on the routes in `src/routes/web.rs` and `src/routes/api.rs`.

Before any middleware runs, the kernel applies the [trusted proxies](#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies"). The default middleware are:

- The global middleware, in order: \[`SecurityHeaders`\], [`TrustHosts`](middleware/struct.TrustHosts.md "struct laravel::http::middleware::TrustHosts"), \[`HandleCors`\], \[`SpoofMethods`\], \[`TrimStrings`\], and \[`ConvertEmptyStringsToNull`\].
- The `web` group, in order: \[`EncryptCookies`\], \[`StartSession`\], and \[`PreventRequestForgery`\].
- The `api` group, which is empty.

Unless middleware sets other limits, every route also has a [`LimitBody`](middleware/struct.LimitBody.md "struct laravel::http::middleware::LimitBody") of 2 MB for a body read into memory, a [`LimitUploads`](middleware/struct.LimitUploads.md "struct laravel::http::middleware::LimitUploads") of 16 MB for a multipart form, and a [`Timeout`](middleware/struct.Timeout.md "struct laravel::http::middleware::Timeout") of 30 seconds.

To customize a default, call [`replace`](#method.replace "method laravel::http::MiddlewareConfig::replace"). To drop one, call [`remove`](#method.remove "method laravel::http::MiddlewareConfig::remove"):

``` rust
use laravel::http::MiddlewareConfig;
use laravel::http::middleware::{PreventRequestForgery, TrimStrings};

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.trust_proxies(["10.0.0.0/8"]);
    middleware.replace(PreventRequestForgery::new().except(["webhooks/*"]));
    middleware.remove::<TrimStrings>();
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MiddlewareConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#696)

### `impl MiddlewareConfig`

<a id="method.trust_proxies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#710)

#### `pub fn trust_proxies<I, S>(&mut self, proxies: I) -> &mut MiddlewareConfig`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

Trust the `X-Forwarded-*` and `Forwarded` headers from the given proxies. Each proxy is an IP address, a network such as `10.0.0.0/8`, or `*` for any address.

The kernel removes those headers from requests that come from any other address. It reads the client’s address from the nearest `X-Forwarded-For` entry that isn’t a trusted proxy. An application that never calls `trust_proxies` trusts no proxies, except on Laravel Cloud, where it trusts every proxy.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when a proxy isn’t an IP address or network. For a list you don’t control, such as one read from the environment, use [`try_trust_proxies`](#method.try_trust_proxies "method laravel::http::MiddlewareConfig::try_trust_proxies").

<a id="method.try_trust_proxies"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#736)

#### `pub fn try_trust_proxies<I, S>( &mut self, proxies: I, ) -> Result<&mut MiddlewareConfig, InvalidProxy>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

Trust proxies as [`trust_proxies`](#method.trust_proxies "method laravel::http::MiddlewareConfig::trust_proxies") does, but return an error instead of panicking when a proxy isn’t an IP address or network. After an error, the trusted proxies stay as they were.

``` rust
use laravel::http::MiddlewareConfig;

fn configure(middleware: &mut MiddlewareConfig, proxies: &str) {
    if let Err(error) = middleware.try_trust_proxies(proxies.split(',')) {
        tracing::warn!("trusting no proxies: {error}");
    }
}
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails with the first proxy that isn’t an IP address or network.

<a id="method.trust_hosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#748)

#### `pub fn trust_hosts<I, S>(&mut self, hosts: I) -> &mut MiddlewareConfig`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Trust requests for only these hosts, instead of the host in `APP_URL` and its subdomains. Each host is a name such as `example.com`, or `*.example.com` for every subdomain. To learn how Laravel checks hosts, check out [`TrustHosts`](middleware/struct.TrustHosts.md "struct laravel::http::middleware::TrustHosts").

<a id="method.replace"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#758)

#### `pub fn replace( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareConfig`

Replace the middleware of the same type, keeping its position. `replace` looks through the global middleware and the `web` and `api` groups.

<a id="method.remove"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#769)

#### `pub fn remove<M>(&mut self) -> &mut MiddlewareConfig`

where M: 'static,

Remove middleware of the given type from the global middleware and the `web` and `api` groups.

<a id="method.append"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#777)

#### `pub fn append( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareConfig`

Add middleware to the end of the global middleware, so it runs after the others.

<a id="method.prepend"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#783)

#### `pub fn prepend( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareConfig`

Add middleware to the start of the global middleware, so it runs before the others.

<a id="method.web"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#789)

#### `pub fn web( &mut self, configure: impl FnOnce(&mut MiddlewareGroup), ) -> &mut MiddlewareConfig`

Configure the `web` group, which runs on routes that use sessions, cookies, and pages.

<a id="method.api"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#795)

#### `pub fn api( &mut self, configure: impl FnOnce(&mut MiddlewareGroup), ) -> &mut MiddlewareConfig`

Configure the `api` group, which runs on stateless API routes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MiddlewareConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#686)

### `impl Clone for MiddlewareConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#686)

#### `fn clone(&self) -> MiddlewareConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MiddlewareConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#686)

### `impl Debug for MiddlewareConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#686)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MiddlewareConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/defaults.rs#12)

### `impl Default for MiddlewareConfig`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/defaults.rs#13)

#### `fn default() -> MiddlewareConfig`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
