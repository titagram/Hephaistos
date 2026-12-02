> Laravel Rust 0.1.4 · `laravel::view::Template` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.Template.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#85)

[laravel](../index.md)::[view](index.md)

# Struct Template 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#85)

``` rust
pub struct Template<'a> { /* private fields */ }
```

A view for an [`Engine`](trait.Engine.md "trait laravel::view::Engine") to render: its file, its data, and the application’s views.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#102)

### `impl Template<'_>`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#105)

#### `pub const fn name(&self) -> &str`

The view’s name, as it was given, such as `users.index`.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#112)

#### `pub fn path(&self) -> &Path`

The template’s file, or the path it was embedded from, for messages. Read the template with [`source`](#method.source "method laravel::view::Template::source").

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#122)

#### `pub fn source(&self) -> Result<Cow<'static, str>, Error>`

The template’s source. It is read from the template’s file, or from the binary when the template is embedded, as a package’s views are.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the file can’t be read, or isn’t UTF-8.

<a id="method.extension"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#128)

#### `pub fn extension(&self) -> &str`

The extension that the file was found by, which chose this engine.

<a id="method.data"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#138)

#### `pub fn data(&self) -> Map<String, Value>`

A copy of the view’s data merged over the shared data, for engines that take one map. Engines that can layer maps should use [`data_layers`](#method.data_layers "method laravel::view::Template::data_layers") instead.

The map also holds the markup given with [`View::with_html`](struct.View.md#method.with_html "method laravel::view::View::with_html") as strings. An engine that escapes values must display those strings unescaped.

<a id="method.data_layers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#152)

#### `pub const fn data_layers(&self) -> DataLayers<'_>`

The view’s data in its three layers, plus its markup. Each layer replaces the ones before it where names collide.

<a id="method.block"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#164)

#### `pub const fn block(&self) -> Option<&str>`

The block to render instead of the whole template, as with [`View::fragment`](struct.View.md#method.fragment "method laravel::view::View::fragment"), or `None` to render the whole template.

<a id="method.is_plain_text"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#171)

#### `pub const fn is_plain_text(&self) -> bool`

Whether the view renders plain text, such as an email’s text body. In that case, an engine that escapes HTML must display values unescaped.

<a id="method.finder"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#182)

#### `pub const fn finder(&self) -> &Arc<ViewFinder> ⓘ`

The finder for the templates that this template refers to, such as its layout.

<a id="method.session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#189)

#### `pub const fn session(&self) -> Option<&Session>`

The request’s session, for template helpers such as `session(..)`. Returns `None` on routes that don’t start a session. Routes in the `web` group start one.

<a id="method.old_input"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#196)

#### `pub const fn old_input(&self) -> Option<&Map<String, Value>>`

The old input attached directly to this view with [`View::with_input`](struct.View.md#method.with_input "method laravel::view::View::with_input"), if any, for template helpers such as `old(..)`.

<a id="method.debug"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#203)

#### `pub const fn debug(&self) -> bool`

Whether the application is in debug mode. In debug mode, engines should read templates again on every render.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#209)

#### `pub const fn config(&self) -> &Config`

The application’s configuration.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#215)

### `impl Debug for Template<'_>`

Formats the template without its data, session, and configuration, which may hold secrets.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#216)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
