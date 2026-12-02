> Laravel Rust 0.1.4 · `laravel::view::TemplateError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.TemplateError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#242)

[laravel](../index.md)::[view](index.md)

# Struct TemplateError 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#242)

``` rust
pub struct TemplateError { /* private fields */ }
```

An error in a template, at a file and line. Engines return these errors so that the debug page can show the template’s source around the line.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TemplateError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#250)

### `impl TemplateError`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#252)

#### `pub fn new( message: impl Into<String>, path: impl Into<PathBuf>, ) -> TemplateError`

Creates an error with `message` in the template at `path`, with no line yet.

<a id="method.line"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#264)

#### `pub const fn line(self, line: usize) -> TemplateError`

Sets the error’s line, counting from one.

<a id="method.contents"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#273)

#### `pub fn contents(self, contents: impl Into<Cow<'static, str>>) -> TemplateError`

Sets the template’s source, as [`Template::source`](struct.Template.md#method.source "method laravel::view::Template::source") or [`ViewFile::contents`](struct.ViewFile.md#method.contents "method laravel::view::ViewFile::contents") read it, for the debug page to show around the line. Without it, the page reads the template’s path, which may not exist on disk for an embedded view.

<a id="method.caused_by"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#280)

#### `pub fn caused_by( self, source: impl Into<Box<dyn Error + Send + Sync>>, ) -> TemplateError`

Sets the error that caused this one.

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#287)

#### `pub fn path(&self) -> &Path`

The template’s file.

<a id="method.line_number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#293)

#### `pub const fn line_number(&self) -> Option<usize>`

The line, counting from one, or `None` when the line is unknown.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TemplateError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#241)

### `impl Debug for TemplateError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#241)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-TemplateError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#302)

### `impl Display for TemplateError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#303)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-TemplateError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#312)

### `impl Error for TemplateError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#313)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)
