> Laravel Rust 0.1.4 · `laravel::head::HeadConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.HeadConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#15)

[laravel](../index.md)::[head](index.md)

# Struct HeadConfig 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#15)

``` rust
pub struct HeadConfig { /* private fields */ }
```

The application’s head layers, configured with [`ApplicationBuilder::with_head`](../foundation/struct.ApplicationBuilder.md#method.with_head) and a package’s [`Registrar::head`](../container/struct.Registrar.md#method.head).

Each call merges into what earlier calls set, so packages set defaults first and the application’s settings win.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-HeadConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#33)

### `impl HeadConfig`

<a id="method.defaults"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#39)

#### `pub fn defaults(&mut self, head: Head) -> &mut HeadConfig`

Merges `head` into the defaults, the lowest layer, which applies to every route and page.

The defaults’ title renders as written. A title from any other layer renders through the [title template](struct.Head.md#method.title_template "method laravel::head::Head::title_template"). The defaults’ Open Graph images, videos, and audio files show only on pages with none of that kind of their own.

<a id="method.errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#46)

#### `pub fn errors(&mut self, head: Head) -> &mut HeadConfig`

Merges `head` into the metadata of every error page. Error metadata takes precedence over route and page metadata.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#58)

#### `pub fn error( &mut self, status: impl IntoStatusCode, head: Head, ) -> &mut HeadConfig`

Merges `head` into the metadata of one error status, given as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"). This metadata takes precedence over [`errors`](#method.errors "method laravel::head::HeadConfig::errors").

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a status code.

<a id="method.inertia_prop"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#71)

#### `pub fn inertia_prop(&mut self, name: impl Into<String>) -> &mut HeadConfig`

Sets the name of the Inertia prop that carries the head. The default is `head`. Pass the same name to the client’s `serverHead` option, such as `head.inertia_prop("_head")` with `serverHead: '_head'`.

A page or shared prop with this name fails the request with a `500`, because the client adds the prop’s strings to the document head as HTML.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-HeadConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#14)

### `impl Debug for HeadConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#14)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-HeadConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#22)

### `impl Default for HeadConfig`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#23)

#### `fn default() -> HeadConfig`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-HeadConfigInternals-for-HeadConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#98)

### `impl HeadConfigInternals for HeadConfig`

<a id="method.inertia_prop_name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/config.rs#99)

#### `fn inertia_prop_name(&self) -> &str`

The name of the Inertia prop that carries the head.
