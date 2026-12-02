> Laravel Rust 0.1.4 · `laravel::view` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/view.rs#1)

[laravel](../index.md)

# Module view 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/view.rs#1)

Views keep your HTML in templates under `resources/views`, apart from the handlers that gather the data a page displays.

[`view`](../fn.view.md "fn laravel::prelude::view") returns a [`View`](struct.View.md "struct laravel::view::View"), and the \[`data!`\] macro builds the data it displays. [`share`](fn.share.md "fn laravel::view::share") and [`ViewConfig::share`](struct.ViewConfig.md#method.share "method laravel::view::ViewConfig::share") give data to every view, [`vite`](fn.vite.md "fn laravel::view::vite") renders Vite’s asset tags, and the [`Engine`](trait.Engine.md "trait laravel::view::Engine") trait adds other template languages. To learn more, check out the [views guide](../../manual/views.md) and the [templates guide](../../manual/templates.md).

Render a view with [`view`](../fn.view.md "fn laravel::prelude::view"), passing its name and the data it displays. Names use dots for directories, so `users.index` is `resources/views/users/index.html`.

``` rust
use laravel::view::{View, data, view};

async fn index() -> View {
    let users = vec!["Taylor", "Abigail"];

    view("users.index", data! { users })
}
```

The [`Engine`](trait.Engine.md "trait laravel::view::Engine") registered for a view’s extension renders the view’s file. The built-in engine, [`MiniJinja`](struct.MiniJinja.md "struct laravel::view::MiniJinja"), renders `.html` files written in Jinja’s syntax. It needs the `minijinja` feature:

``` text
{% extends "layouts.app" %}

{% block content %}
  <ul>
    {% for user in users %}
      <li>{{ user }}</li>
    {% endfor %}
  </ul>
{% endblock %}
```

Packages add engines for other kinds of templates, and views of their own, through [`ViewConfig`](struct.ViewConfig.md "struct laravel::view::ViewConfig").

<a id="modules"></a>

## Modules

[minijinja](https://docs.rs/laravel-rust/0.1.4/laravel/view/minijinja/index.html)  
<img src="https://github.com/mitsuhiko/minijinja/raw/main/artwork/logo.png" width="320" />

**MiniJinja: a powerful template engine for Rust with minimal dependencies**

<a id="structs"></a>

## Structs

[Attributes](struct.Attributes.md)  
The attributes of an element, such as the attributes a component receives. They display as HTML, with each value escaped unless it’s [`Html`](struct.Html.md "struct laravel::view::Html"). In templates, the function is `attributes(..)`.

[DataLayers](struct.DataLayers.md)  
A view’s data in layers, as [`Template::data_layers`](struct.Template.md#method.data_layers "method laravel::view::Template::data_layers") returns it.

[Html](struct.Html.md)  
HTML markup that a response sends as `text/html`. It holds either a rendered [`View`](struct.View.md "struct laravel::view::View") or markup of your own from [`Html::raw`](struct.Html.md#method.raw "associated function laravel::view::Html::raw").

[MiniJinja](struct.MiniJinja.md)  
Renders views in Jinja’s syntax with `MiniJinja`. It is the default engine, for `.html` files.

[Template](struct.Template.md)  
A view for an [`Engine`](trait.Engine.md "trait laravel::view::Engine") to render: its file, its data, and the application’s views.

[TemplateError](struct.TemplateError.md)  
An error in a template, at a file and line. Engines return these errors so that the debug page can show the template’s source around the line.

[View](struct.View.md)  
A view to render with some data, created by [`view`](../fn.view.md "fn laravel::prelude::view"). It renders when it is sent as a response or when you call [`render`](struct.View.md#method.render "method laravel::view::View::render").

[ViewConfig](struct.ViewConfig.md)  
Configures views: engines, namespaces, shared data, and the `MiniJinja` environment. A service provider receives it through its registrar, and an application receives it in [`with_views`](../foundation/struct.ApplicationBuilder.md#method.with_views).

[ViewData](struct.ViewData.md)  
A view’s data: a map of names to values, each serialized to JSON when it is added. Rendering the view reports any value that couldn’t be serialized.

[ViewFile](struct.ViewFile.md)  
A view’s file, and the extension that picks its engine.

[ViewFinder](struct.ViewFinder.md)  
Finds view files by name, for engines that resolve the templates a template refers to. Get one from [`Template::finder`](struct.Template.md#method.finder "method laravel::view::Template::finder").

<a id="enums"></a>

## Enums

[AttributeValue](enum.AttributeValue.md)  
The value of one of an element’s [`Attributes`](struct.Attributes.md "struct laravel::view::Attributes").

[ViewError](enum.ViewError.md)  
Why a view’s file can’t be found.

[ViewSource](enum.ViewSource.md)  
Where a namespace’s views live: a directory, or files embedded in the binary with [`embed!`](../macro.embed.md), as a package’s views are.

<a id="traits"></a>

## Traits

[Engine](trait.Engine.md)  
Renders the templates with one file extension, such as `MiniJinja`’s `.html`.

[IntoViewData](trait.IntoViewData.md)  
Conversion into a view’s [`ViewData`](struct.ViewData.md "struct laravel::view::ViewData"), for [`view`](../fn.view.md "fn laravel::prelude::view")’s data argument.

<a id="functions"></a>

## Functions

[csp_nonce](fn.csp_nonce.md)  
Returns the Content Security Policy nonce set for the current request with [`use_csp_nonce`](fn.use_csp_nonce.md "fn laravel::view::use_csp_nonce"), or `None` when no nonce was set.

[exists](fn.exists.md)  
Whether a view with this name exists, in the application’s views or a package’s.

[js](fn.js.md)  
Converts a value into a JavaScript expression that is safe in a `<script>` and in any attribute with either quote style, such as Alpine’s `x-data`. In templates, the `js` filter does the same.

[share](fn.share.md)  
Shares a value with every view rendered for the current request, such as the signed-in user from a middleware. A view’s own data takes precedence when names match.

[use_csp_nonce](fn.use_csp_nonce.md)  
Sets a Content Security Policy nonce for the current request.

[view](fn.view.md)  
A view to render with some data, returned from a handler or rendered with [`View::render`](struct.View.md#method.render "method laravel::view::View::render").

[vite](fn.vite.md)  
Returns the `<script>` and `<link>` tags for Vite entry points, such as `vite(["resources/js/app.ts"])`. In templates, the helper is `vite(..)`.

[vite_react_refresh](fn.vite_react_refresh.md)  
Returns React Fast Refresh’s preamble, which a React app needs before its asset tags while Vite’s dev server runs. Otherwise, it returns empty markup. In templates, the helper is `vite_react_refresh()`.
