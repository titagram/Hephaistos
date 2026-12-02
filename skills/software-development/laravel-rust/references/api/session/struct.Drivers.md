> Laravel Rust 0.1.4 · `laravel::session::Drivers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/struct.Drivers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#31)

[laravel](../index.md)::[session](index.md)

# Struct Drivers 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#31)

``` rust
pub struct Drivers { /* private fields */ }
```

The session drivers that `SESSION_DRIVER` selects from. You may add a store of your own here.

Only the selected driver’s factory runs, when a request first uses the session. A later registration under the same name replaces an earlier one, including a built-in driver.

``` rust
use laravel::{Application, session::MemoryStore};

Application::configure().with_services(|app| {
    app.singleton(|_| async { Ok(MemoryStore::default()) });
    app.sessions()
        .extend("shared", |app| async move { app.resolve::<MemoryStore>().await });
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#43)

### `impl Drivers`

<a id="method.extend"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#49)

#### `pub fn extend<S, F, Fut>(&mut self, name: &str, factory: F) -> &mut Drivers`

where S: [SessionStore](trait.SessionStore.md), F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](../container/struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<S, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Register a store factory under a case-insensitive driver name.

The factory receives the container, with the final configuration, and may resolve services. When the factory fails, the request fails, and the next request calls the factory again.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#35)

### `impl Debug for Drivers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Drivers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#30)

### `impl Default for Drivers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/drivers.rs#30)

#### `fn default() -> Drivers`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
