> Laravel Rust 0.1.4 · `laravel::view::Engine` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/trait.Engine.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#55)

[laravel](../index.md)::[view](index.md)

# Trait Engine 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#55)

``` rust
pub trait Engine:
    Send
    + Sync
    + 'static {
    // Required method
    fn render(&self, template: &Template<'_>) -> Result<Html, Error>;
}
```

Renders the templates with one file extension, such as `MiniJinja`’s `.html`.

Register an engine for its extension with [`ViewConfig::engine`](struct.ViewConfig.md#method.engine "method laravel::view::ViewConfig::engine"). Views with that extension then render through it:

``` rust
use laravel::view::{Engine, Html, Template, ViewConfig};

/// Renders Markdown views, such as `resources/views/about.md`.
struct Markdown;

impl Engine for Markdown {
    fn render(&self, template: &Template<'_>) -> laravel::Result<Html> {
        let markdown = template.source()?;
        Ok(Html::raw(markdown_to_html(&markdown)))
    }
}

fn views(views: &mut ViewConfig) {
    views.engine("md", Markdown);
}
```

Engines read templates with [`Template::source`](struct.Template.md#method.source "method laravel::view::Template::source") and [`ViewFile::contents`](struct.ViewFile.md#method.contents "method laravel::view::ViewFile::contents"), never from their path, because a package’s views are embedded in the binary.

The framework keeps one engine per registration. An engine may serve several applications, such as in tests, so it should key anything it caches by the application’s [`ViewFinder`](struct.ViewFinder.md "struct laravel::view::ViewFinder"). In debug mode, which [`Template::debug`](struct.Template.md#method.debug "method laravel::view::Template::debug") reports, edited templates should show on the next render without a restart.

Errors in a template should be [`TemplateError`](struct.TemplateError.md "struct laravel::view::TemplateError")s, so that the debug page shows the file and line. Engines should offer templates the framework’s helpers in their own syntax: [`vite`](fn.vite.md "fn laravel::view::vite"), [`vite_react_refresh`](fn.vite_react_refresh.md "fn laravel::view::vite_react_refresh"), [`js`](fn.js.md "fn laravel::view::js"), [`url::to`](../url/fn.to.md "fn laravel::url::to"), [`url::vendor_asset`](../url/fn.vendor_asset.md "fn laravel::url::vendor_asset"), [`session::csrf_token`](../session/fn.csrf_token.md "fn laravel::session::csrf_token"), [`csrf_field`](../session/fn.csrf_field.md "fn laravel::session::csrf_field"), the session’s values from [`Template::session`](struct.Template.md#method.session "method laravel::view::Template::session"), and [`Attributes`](struct.Attributes.md "struct laravel::view::Attributes") for components’ attributes.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#63)

#### `fn render(&self, template: &Template<'_>) -> Result<Html, Error>`

Renders the template, or only its [block](struct.Template.md#method.block "method laravel::view::Template::block") when one is requested. An engine without blocks should fail when a block is requested.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the template can’t be read, isn’t valid, or fails to render. The response is a `500`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Engine-for-Arc%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#66)

### impl\<E\> [Engine](trait.Engine.md) for [Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<E\>

where E: [Engine](trait.Engine.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#67)

#### `fn render(&self, template: &Template<'_>) -> Result<Html, Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Engine-for-MiniJinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#210)

### `impl Engine for MiniJinja`
