> Laravel Rust 0.1.4 · `laravel::inertia::RootPage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.RootPage.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#883)

[laravel](../index.md)::[inertia](index.md)

# Struct RootPage 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#883)

``` rust
pub struct RootPage<'a> { /* private fields */ }
```

The page of a first visit, for [`Middleware::root_view`](trait.Middleware.md#method.root_view "method laravel::inertia::Middleware::root_view"): its body, its head elements, and its data for the root view.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#888)

### `impl RootPage<'_>`

<a id="method.page"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#891)

#### `pub const fn page(&self) -> &Page`

The page’s component, props, URL, and asset version.

<a id="method.head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#897)

#### `pub fn head(&self) -> Html`

The page’s `<head>` elements: the [head](../head/index.md "mod laravel::head")’s tags with their `data-inertia` keys, followed by the elements that SSR rendered and the head doesn’t cover.

<a id="method.body"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#903)

#### `pub fn body(&self) -> Html`

The page’s body: the page data and the element that the app mounts in. When SSR is on, the element holds the server-rendered markup.

<a id="method.ssr"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#909)

#### `pub const fn ssr(&self) -> bool`

Whether the page was server-side rendered.

<a id="method.view_data"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#915)

#### `pub const fn view_data(&self) -> &Map<String, Value>`

The data for the root view only, from [`Page::with_view_data`](struct.Page.md#method.with_view_data "method laravel::inertia::Page::with_view_data").

<a id="method.view"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#936)

#### `pub fn view(&self, name: &str) -> View`

Returns the view `name` to render as the root view, with this data:

- `page` holds the page, as in `{{ page.component }}`.
- `inertia` holds the page’s body, as markup.
- `inertia_head` holds the page’s head elements, as markup.
- The page’s [view data](struct.Page.md#method.with_view_data "method laravel::inertia::Page::with_view_data") is added as well.

``` text
<head>
  {{ vite("resources/js/app.tsx", "resources/js/pages/" ~ page.component ~ ".tsx") }}
  {{ inertia_head }}
</head>
<body>
  {{ inertia }}
</body>
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#949)

### `impl Debug for RootPage<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#950)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
