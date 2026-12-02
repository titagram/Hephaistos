> Laravel Rust 0.1.4 · `laravel::auth::social::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#118)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#118)

``` rust
pub struct Drivers { /* private fields */ }
```

The providers that users can log in with, by name. `google`, `github`, and `microsoft` are registered already, and you may add your own:

``` rust
use laravel::Application;

Application::configure().with_services(|app| {
    app.social().extend("gitlab", |_config| GitLab { url: "https://gitlab.com".into() });
});
```

Each factory runs once, while the application starts, with the final configuration. A later registration under the same name replaces an earlier one, including a built-in provider.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#142)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#150)

#### `pub fn extend<D, F>( &mut self, name: impl Into<Provider>, factory: F, ) -> &mut Self`

where D: [Driver](trait.Driver.md), F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(&[Config](../../config/struct.Config.md)) -\> D + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Registers a provider under a name, such as `gitlab`. The name is the `{provider}` in the routes, and the prefix of the variables that hold its OAuth client, such as `GITLAB_CLIENT_ID`.

The factory receives the final configuration, so it may read the provider’s own [configuration section](../../config/struct.Section.md "struct laravel::config::Section"), such as the address of a self-hosted server.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#134)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#135)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#122)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#123)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
