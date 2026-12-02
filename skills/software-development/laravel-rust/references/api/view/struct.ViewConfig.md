> Laravel Rust 0.1.4 · `laravel::view::ViewConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.ViewConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#26)

[laravel](../index.md)::[view](index.md)

# Struct ViewConfig 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#26)

``` rust
pub struct ViewConfig { /* private fields */ }
```

Configures views: engines, namespaces, shared data, and the `MiniJinja` environment. A service provider receives it through its registrar, and an application receives it in [`with_views`](../foundation/struct.ApplicationBuilder.md#method.with_views).

``` rust
use laravel::config::Config;
use laravel::view::ViewConfig;

fn views(views: &mut ViewConfig, config: &Config) {
    views
        .share("support_email", config.mail.from.email())
        .namespace("billing", "vendor/billing/resources/views");
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ViewConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#35)

### `impl ViewConfig`

<a id="method.engine"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#39)

#### `pub fn engine( &mut self, extension: &str, engine: impl Engine, ) -> &mut ViewConfig`

Renders views with this extension, such as `"twig"`, through `engine`, replacing any engine for it. A leading dot is ignored. For a view whose name has no extension, the finder tries the most recently registered engine’s extension first.

<a id="method.namespace"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#60)

#### `pub fn namespace( &mut self, namespace: &str, source: impl Into<ViewSource>, ) -> &mut ViewConfig`

Finds views named `namespace::name` in a directory, or in files embedded with [`embed!`](../macro.embed.md), replacing any source for the namespace. A relative directory resolves against the application’s base path.

``` rust
fn views(views: &mut ViewConfig) {
    // `mail::receipt` is `resources/mail/receipt.html`...
    views.namespace("mail", "resources/mail");
}
```

A package embeds its views so that a deployed binary includes them, as in `views.namespace("billing", laravel::embed!("resources/views"))`.

<a id="method.share"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#82)

#### `pub fn share(&mut self, key: &str, value: impl Serialize) -> &mut ViewConfig`

Shares a value with every view the application renders, under `key`. A view’s own data replaces the shared value when the names match.

To share data with the views of one request, such as the signed-in user, call [`view::share`](fn.share.md "fn laravel::view::share") from a middleware instead.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the value can’t be serialized as JSON, such as a map whose keys aren’t strings.

<a id="method.minijinja"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#109)

#### `pub fn minijinja( &mut self, configure: impl Fn(&mut Environment<'static>) + Send + Sync + 'static, ) -> &mut ViewConfig`

Configures the built-in `MiniJinja` environment, such as to add filters and functions of your own.

Each call adds to the environment, whichever extensions the engine is registered for. A package’s provider and the application can each configure the environment without replacing the other’s configuration. The application’s `with_views` runs last.

``` rust
use laravel::view::ViewConfig;

fn views(views: &mut ViewConfig) {
    views.minijinja(|environment| {
        environment.add_filter("money", |cents: i64| format!("${}.{:02}", cents / 100, cents % 100));
        environment.add_function("year", || laravel::now().year());
    });
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ViewConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#161)

### `impl Debug for ViewConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#162)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-ViewConfigInternals-for-ViewConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#130)

### `impl ViewConfigInternals for ViewConfig`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#131)

#### `fn new(config: &Config) -> ViewConfig`

An empty configuration, whose relative namespace directories resolve against the application’s base path.

<a id="method.build"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/config.rs#142)

#### `fn build(self, config: &Config) -> Views`

The application’s views, as configured.
