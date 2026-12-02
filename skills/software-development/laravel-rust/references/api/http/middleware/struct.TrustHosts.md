> Laravel Rust 0.1.4 · `laravel::http::middleware::TrustHosts` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.TrustHosts.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#26)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct TrustHosts 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#26)

``` rust
pub struct TrustHosts { /* private fields */ }
```

Rejects requests for hosts that the application isn’t served at, with a `400 Bad Request`.

Laravel builds absolute URLs, such as the links in a password reset email, from the host a request was made to. Without this check, a request with a forged `Host` header could make those links point at another site.

By default, `TrustHosts` trusts the host in `APP_URL` and its subdomains. It checks nothing in the `local` and `testing` environments. It runs as global middleware, and you set the trusted hosts with [`MiddlewareConfig::trust_hosts`](../struct.MiddlewareConfig.md#method.trust_hosts "method laravel::http::MiddlewareConfig::trust_hosts"):

``` rust
use laravel::http::MiddlewareConfig;

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.trust_hosts(["example.com", "*.example.com"]);
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#38)

### `impl TrustHosts`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#41)

#### `pub fn new() -> TrustHosts`

Trust the host in `APP_URL` and its subdomains. This is the default.

<a id="method.only"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#48)

#### `pub fn only<I, S>(hosts: I) -> TrustHosts`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Trust only these hosts. Each host is a name such as `example.com`, or `*.example.com` for every subdomain but not `example.com` itself. `*` trusts any host. Names are compared without regard to letter case.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

### `impl Clone for TrustHosts`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

#### `fn clone(&self) -> TrustHosts`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

### `impl Debug for TrustHosts`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

### `impl Default for TrustHosts`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#25)

#### `fn default() -> TrustHosts`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-TrustHosts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#76)

### `impl Middleware for TrustHosts`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/hosts.rs#77)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
