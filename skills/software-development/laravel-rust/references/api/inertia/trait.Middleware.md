> Laravel Rust 0.1.4 · `laravel::inertia::Middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.Middleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#37)

[laravel](../index.md)::[inertia](index.md)

# Trait Middleware 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#37)

``` rust
pub trait Middleware:
    Send
    + Sync
    + 'static {
    // Provided methods
    fn root_view(&self, page: &RootPage<'_>) -> Result<Html, Error> { ... }
    fn version(&self) -> Option<String> { ... }
    fn share(
        &self,
        request: &Request,
    ) -> impl Future<Output = Result<Props, Error>> + Send { ... }
    fn configure(&self, config: Config) -> Config { ... }
    fn error_page(&self) -> Option<&str> { ... }
}
```

Handles Inertia requests. Every method has a default, so you override only the methods you need, such as [`share`](#method.share "method laravel::inertia::Middleware::share") to share props with every page.

Append the middleware to the `web` group with [`middleware`](fn.middleware.md "fn laravel::inertia::middleware"), as in `web.append(inertia::middleware(HandleInertiaRequests))`.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.root_view"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#64)

#### `fn root_view(&self, page: &RootPage<'_>) -> Result<Html, Error>`

Renders the root view, which is the HTML document that the page renders in on a first visit. By default, the root view is the view `app`, rendered with [`RootPage::view`](struct.RootPage.md#method.view "method laravel::inertia::RootPage::view"). With the default engine, that view is `resources/views/app.html`.

Override this method to render another view or HTML of your own.

``` rust
use laravel::inertia::{self, RootPage};
use laravel::view::Html;

struct HandleInertiaRequests;

impl inertia::Middleware for HandleInertiaRequests {
    fn root_view(&self, page: &RootPage<'_>) -> laravel::Result<Html> {
        Ok(Html::raw(format!(
            "<!DOCTYPE html><html><head>{}</head><body>{}</body></html>",
            page.head(),
            page.body()
        )))
    }
}
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails with a `500` when the root view can’t be rendered, as with any view.

<a id="method.version"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#70)

#### `fn version(&self) -> Option<String>`

The asset version. When a client has a different version, its next visit is a full page load. The default, `None`, uses a hash of Vite’s build manifest.

<a id="method.share"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#110)

#### `fn share( &self, request: &Request, ) -> impl Future<Output = Result<Props, Error>> + Send`

Props shared with every page, such as the application’s name or the signed-in user.

This method runs on every request that passes through this middleware, before the handler and before any middleware that runs after this one. Wrap values that depend on the handler’s work, or that are expensive to compute, in [`lazy`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.lazy.html "fn laravel::inertia::props::lazy"). Lazy values are computed when a page renders.

When a prop fails to resolve and [`error_page`](#method.error_page "method laravel::inertia::Middleware::error_page") is set, this method runs again, so that the error page has the shared props too. A shared prop that fails on the error page is left out of that page.

``` rust
use laravel::http::Request;
use laravel::inertia::{self, Props, props};

struct HandleInertiaRequests;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, request: &Request) -> laravel::Result<Props> {
        let session = request.session()?.clone();

        Ok(props! {
            status => session.get::<String>("status"),
            cartCount => inertia::lazy(move || async move {
                session.get::<Vec<String>>("cart").unwrap_or_default().len()
            }),
        })
    }
}
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

An error fails the request. The error renders the same way as errors outside Inertia, with the application’s error views or the built-in page. It doesn’t render with [`error_page`](#method.error_page "method laravel::inertia::Middleware::error_page"), because that page would share the same failing props.

<a id="method.configure"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#121)

#### `fn configure(&self, config: Config) -> Config`

Adjusts anything else about how pages render, such as encrypting the history of every page. Return the changed `config`. The default returns `config` unchanged.

Render the root view with [`root_view`](#method.root_view "method laravel::inertia::Middleware::root_view") rather than [`Config::root_view`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Config.html#method.root_view "method laravel::inertia::Config::root_view"), because `root_view` replaces it. Only failures in `root_view` reach the application’s error handling.

<a id="method.error_page"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#133)

#### `fn error_page(&self) -> Option<&str>`

The page component that renders errors, such as `Error`. The page receives an `error` prop that holds the error’s `status` and `message`, along with the shared props. A shared prop that fails to resolve is left out of the error page, so treat shared props there as optional.

The default, `None`, renders errors the same way as errors outside Inertia, with the application’s error views or the built-in page. Requests that expect JSON still get JSON, and server errors in debug mode still get the debug page.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
