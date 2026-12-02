> Laravel Rust 0.1.4 · `laravel::foundation::Providers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.Providers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#164)

[laravel](../index.md)::[foundation](index.md)

# Struct Providers 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#164)

``` rust
pub struct Providers(/* private fields */);
```

The application’s service providers, in the order they run.

Package providers usually come first, followed by any providers of the application’s own.

``` rust
use laravel::foundation::ServiceProvider;

pub struct StripeServiceProvider;

impl ServiceProvider for StripeServiceProvider {}

let app = laravel::Application::configure()
    .with_providers(|providers| {
        providers.add(StripeServiceProvider);
    })
    .create();

assert_eq!(app.providers().names().len(), 1);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#190)

### `impl Providers`

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#192)

#### `pub fn add<P: ServiceProvider>(&mut self, provider: P) -> &mut Self`

Add a provider after the providers already added.

<a id="method.names"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#201)

#### `pub fn names(&self) -> impl ExactSizeIterator<Item = &'static str>`

The providers’ names, in order.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#163)

### `impl Clone for Providers`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#163)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#214)

### `impl Debug for Providers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#215)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#163)

### `impl Default for Providers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#163)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
