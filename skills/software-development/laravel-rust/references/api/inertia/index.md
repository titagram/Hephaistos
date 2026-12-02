> Laravel Rust 0.1.4 · `laravel::inertia` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/inertia.rs#1)

[laravel](../index.md)

# Module inertia 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/inertia.rs#1)

[Inertia](https://inertiajs.com) lets you build a single-page app with React, Vue, or Svelte while your Rust handlers keep the routing, controllers, and data.

The [`Middleware`](trait.Middleware.md "trait laravel::inertia::Middleware") trait shares props with every page and configures pages. Handlers call [`render`](fn.render.md "fn laravel::inertia::render"), [`flash`](fn.flash.md "fn laravel::inertia::flash"), and [`location`](fn.location.md "fn laravel::inertia::location"), and build props with helpers such as [`lazy`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.lazy.html "fn laravel::inertia::props::lazy") and [`defer`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.defer.html "fn laravel::inertia::props::defer"). [`on`](fn.on.md "fn laravel::inertia::on") makes a prop live. To learn more, check out the [Inertia guide](../../manual/inertia.md).

Add a `HandleInertiaRequests` middleware to the `web` group:

``` rust
use laravel::http::{MiddlewareConfig, Request};
use laravel::inertia::{self, Props, props};

pub struct HandleInertiaRequests;

impl inertia::Middleware for HandleInertiaRequests {
    async fn share(&self, _request: &Request) -> laravel::Result<Props> {
        Ok(props! { name => laravel::config().app.name.clone() })
    }
}

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.web(|web| {
        web.append(inertia::middleware(HandleInertiaRequests));
    });
}
```

Handlers then render pages with [`render`](fn.render.md "fn laravel::inertia::render"):

``` rust
use laravel::inertia::{self, Page, props};

pub async fn show() -> Page {
    inertia::render("Users/Show", props! { name => "Taylor" })
}
```

[`share`](fn.share.md "fn laravel::inertia::share"), [`flash`](fn.flash.md "fn laravel::inertia::flash"), [`location`](fn.location.md "fn laravel::inertia::location"), [`clear_history`](fn.clear_history.md "fn laravel::inertia::clear_history"), [`encrypt_history`](fn.encrypt_history.md "fn laravel::inertia::encrypt_history"), and [`preserve_fragment`](fn.preserve_fragment.md "fn laravel::inertia::preserve_fragment") are also functions that handlers call directly. For anything else, take the request’s [`Inertia`](struct.Inertia.md "struct laravel::inertia::Inertia") as a handler argument.

By default, a first visit renders the [view](../view/index.md "mod laravel::view") `app`, at `resources/views/app.html`, as the root view. Assets come from Vite, and the asset version is a hash of Vite’s build manifest. Laravel renders pages on the server when [`config::inertia::Inertia::ssr`](../config/inertia/struct.Inertia.md#structfield.ssr "field laravel::config::inertia::Inertia::ssr") is on, such as with `INERTIA_SSR=true`.

<a id="modules"></a>

## Modules

[props](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/props/index.html)  
Page props: the data a page component receives, and the behavior that controls when and how each prop is sent.

<a id="macros"></a>

## Macros

[props](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/macro.props.html)  
Build a set of [`Props`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Props.html "struct laravel::inertia::props::Props"): from the variables it names, `name => value` pairs, or `"name" => value` pairs for keys that aren’t Rust identifiers, such as dotted paths. A key is the name as written.

<a id="structs"></a>

## Structs

[Adapter](struct.Adapter.md)  
An Inertia [`Middleware`](trait.Middleware.md "trait laravel::inertia::Middleware") adapted into group middleware. Create one with [`middleware()`](fn.middleware.md "fn laravel::inertia::middleware").

[AssertablePage](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.AssertablePage.html)  
A page under test. Each assertion panics with a descriptive message when it fails.

[Config](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Config.html)  
How Inertia renders pages for an application.

[Inertia](struct.Inertia.md)  
The current request’s Inertia handle, available as a handler extractor or from [`Request::inertia`](../http/struct.Request.md#method.inertia "method laravel::http::Request::inertia").

[LiveChannel](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.LiveChannel.html)  
A broadcast channel a live prop listens on.

[LiveListener](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.LiveListener.html)  
The broadcast events on a channel that refresh a live prop.

[Page](struct.Page.md)  
A page render, returned from a handler by [`render`](fn.render.md "fn laravel::inertia::render") or [`Inertia::render`](struct.Inertia.md#method.render "method laravel::inertia::Inertia::render").

[PageObject](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.PageObject.html)  
The page object.

[Prop](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html)  
A single page prop.

[Props](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Props.html)  
An ordered set of page props.

[RootPage](struct.RootPage.md)  
The page of a first visit, for [`Middleware::root_view`](trait.Middleware.md#method.root_view "method laravel::inertia::Middleware::root_view"): its body, its head elements, and its data for the root view.

[ScrollMetadata](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.ScrollMetadata.html)  
The pagination metadata the client’s `<InfiniteScroll>` component uses to request the previous and next pages.

[ValidationErrors](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.ValidationErrors.html)  
Validation error messages, by field.

<a id="enums"></a>

## Enums

[ChannelType](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/enum.ChannelType.html)  
The type of a [`LiveChannel`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.LiveChannel.html "struct laravel::inertia::LiveChannel").

<a id="traits"></a>

## Traits

[IntoProp](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.IntoProp.html)  
Conversion into a [`Prop`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html "struct laravel::inertia::props::Prop").

[IntoProps](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.IntoProps.html)  
Conversion into the props of a page.

[Middleware](trait.Middleware.md)  
Handles Inertia requests. Every method has a default, so you override only the methods you need, such as [`share`](trait.Middleware.md#method.share "method laravel::inertia::Middleware::share") to share props with every page.

[ProvidesScrollMetadata](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.ProvidesScrollMetadata.html)  
A value that can describe its own pagination state.

<a id="functions"></a>

## Functions

[always](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.always.html)  
A prop that is sent with every response, even partial reloads that didn’t ask for it.

[clear_history](fn.clear_history.md)  
Clears the browser history on the next page, so encrypted pages can’t be restored.

[deep_merge](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.deep_merge.html)  
A prop that is deep merged with its client-side value.

[defer](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.defer.html)  
A prop the client fetches right after the first render, so a slow prop doesn’t hold up the page.

[encrypt_history](fn.encrypt_history.md)  
Encrypts the current request’s page in the browser history.

[flash](fn.flash.md)  
Flashes data to the next page. The data goes in the page’s `flash` field rather than its props, so the browser’s history doesn’t keep it. Use it for notifications:

[lazy](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.lazy.html)  
A prop computed by a callback, which only runs when the prop is part of the response, after the handler has returned. The callback owns what it uses, so move values into it.

[live](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.live.html)  
A prop the client refreshes with a partial reload whenever it receives one of the listeners’ broadcast events.

[location](fn.location.md)  
Returns a response that sends the browser to a URL with a full page load rather than an Inertia visit, such as to an external payment page. Return the response from the handler.

[merge](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.merge.html)  
A prop that is appended to its client-side value instead of replacing it.

[middleware](fn.middleware.md)  
Adapts an Inertia [`Middleware`](trait.Middleware.md "trait laravel::inertia::Middleware") into middleware for a group, as [`layer`](../http/fn.layer.md "fn laravel::http::layer") adapts a tower layer:

[null](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.null.html)  
A prop whose value is JSON `null`.

[on](fn.on.md)  
Returns the listeners for a broadcast event, for a [live](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.live "method laravel::inertia::Prop::live") prop. There is one listener on each of the event’s channels, for the event’s broadcast name. `on` doesn’t dispatch the event or call `broadcast_when`.

[on_channel](fn.on_channel.md)  
Returns the listener for a broadcast event on `channel`, for a [live](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.live "method laravel::inertia::Prop::live") prop, without needing an instance of the event.

[once](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.once.html)  
A prop that is resolved once and remembered by the client on later visits.

[optional](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.optional.html)  
A prop that is only sent when a partial reload asks for it.

[preserve_fragment](fn.preserve_fragment.md)  
Keeps the URL fragment of the current visit across the next redirect.

[render](fn.render.md)  
Renders a page component with its props as the current request’s page. Return the [`Page`](struct.Page.md "struct laravel::inertia::Page") from a handler:

[scroll](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.scroll.html)  
An infinite scroll prop, from a page of items that describes its pages with [`ProvidesScrollMetadata`](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.ProvidesScrollMetadata.html "trait laravel::inertia::props::ProvidesScrollMetadata"). The items go under the page’s `data` key.

[scroll_with](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.scroll_with.html)  
An infinite scroll prop, from a callback that loads a page of items. The callback may return a `Result`. Its error fails the response, unless the prop is [rescued](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.rescue "method laravel::inertia::Prop::rescue").

[share](fn.share.md)  
Shares a prop with the current request’s page.

[try_lazy](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.try_lazy.html)  
A prop computed by a fallible callback. An error fails the response, unless the prop is [rescued](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Prop.html#method.rescue "method laravel::inertia::Prop::rescue").

<a id="types"></a>

## Type Aliases

[HttpResponse](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/type.HttpResponse.html)  
The HTTP response type of the framework-agnostic core.
