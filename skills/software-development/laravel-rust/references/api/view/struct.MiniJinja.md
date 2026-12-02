> Laravel Rust 0.1.4 · `laravel::view::MiniJinja` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.MiniJinja.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#41)

[laravel](../index.md)::[view](index.md)

# Struct MiniJinja 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#41)

``` rust
pub struct MiniJinja { /* private fields */ }
```

Renders views in Jinja’s syntax with `MiniJinja`. It is the default engine, for `.html` files.

Templates find each other with view names, as in `{% extends "layouts.app" %}`, and have the framework’s helpers: the functions `vite(..)`, `vite_react_refresh()`, `url(..)`, `route(..)`, `vendor_asset(..)`, `head()`, `csrf_token()`, `csrf_field()`, `session(name)`, `old(name)`, `error(name)`, `feature(name)`, and `attributes(..)`, the filters `js`, `date`, `for_humans`, and `compact_for_humans`, and the globals `app_name` and `app_url`. Strings escape HTML special characters without escaping slashes, `None` prints nothing, and printing or looping over data a view wasn’t given is an error.

`date` and `for_humans` read a timestamp such as `2026-10-05T14:30:00Z`, a date and time without a zone, a date such as `2026-10-05`, or a Unix timestamp. They read a value without an offset as UTC, or in the timezone given as `date(tz=..)`. `for_humans` describes a date without a time in days, so today’s date is `today`. A missing date displays nothing. `compact_for_humans` takes the same values as `for_humans` and abbreviates the unit.

Add filters and functions of your own with [`ViewConfig::minijinja`](struct.ViewConfig.md#method.minijinja "method laravel::view::ViewConfig::minijinja").

The engine needs the `minijinja` feature, which is on by default. An application that renders no views of its own may turn off the default features and keep the ones it uses, such as `inertia`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MiniJinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#52)

### `impl MiniJinja`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#55)

#### `pub fn new() -> MiniJinja`

Creates the engine with the framework’s helpers.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-MiniJinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#253)

### `impl Debug for MiniJinja`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#254)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MiniJinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#204)

### `impl Default for MiniJinja`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#205)

#### `fn default() -> MiniJinja`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Engine-for-MiniJinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#210)

### `impl Engine for MiniJinja`

<a id="method.render"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/jinja.rs#211)

#### `fn render(&self, template: &Template<'_>) -> Result<Html, Error>`

Renders the template, or only its [block](struct.Template.md#method.block "method laravel::view::Template::block") when one is requested. An engine without blocks should fail when a block is requested. [Read more](trait.Engine.md#tymethod.render)
