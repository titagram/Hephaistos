> Laravel Rust 0.1.4 · `laravel::container::Container` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/struct.Container.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#466)

[laravel](../index.md)::[container](index.md)

# Struct Container 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#466)

``` rust
pub struct Container { /* private fields */ }
```

A handle to the application’s services, for resolving them.

Factories receive a `Container` to resolve the services they depend on. Providers’ [`boot`](../foundation/trait.ServiceProvider.md#method.boot) methods and the application’s [`booted`](../foundation/struct.ApplicationBuilder.md#method.booted) callbacks receive one to validate services or build them at boot.

``` rust
use laravel::container::Container;

async fn boot(app: &Container) -> laravel::Result<()> {
    app.resolve::<Search>().await?.validate()
}
```

[`resolve`](#method.resolve "method laravel::container::Container::resolve") returns a shared handle, so you can’t assign a service’s fields. Configure the service in its factory instead:

[ⓘ](struct.Container.md)

``` rust
use laravel::container::Container;
struct Search { host: String }
async fn boot(app: &Container) -> laravel::Result<()> {
    app.resolve::<Search>().await?.host = "search.example.com".into();
    Ok(())
}
```

A service may keep the container its factory received. The container holds the services weakly, so it doesn’t keep the application alive, and resolving through it after the application is dropped fails.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Container"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#474)

### `impl Container`

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#477)

#### `pub fn config(&self) -> &Config`

Returns the application’s final configuration, after every config file has run.

<a id="method.resolve"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#491)

#### `pub async fn resolve<T>(&self) -> Result<Arc<T>, Error>`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Resolves a service, building it if it’s a transient service or a singleton that isn’t built yet.

Returns a shared handle, ready to keep in another service’s `Arc<T>` field. `T` needn’t be `Clone`.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when no service is registered as `T`, when its factory fails or panics, when the service depends on itself, or when the application has been dropped.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Container"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#465)

### `impl Clone for Container`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#465)

#### `fn clone(&self) -> Container`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-ContainerInternals-for-Container"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#531)

### `impl ContainerInternals for Container`

<a id="method.built"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#532)

#### `fn built<T>(&self) -> Option<Arc<T>>`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Return a service that has already been built as a singleton or instance, without building it.

<a id="impl-Debug-for-Container"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#537)

### `impl Debug for Container`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/services.rs#538)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
