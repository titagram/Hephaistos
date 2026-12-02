> Laravel Rust 0.1.4 · `laravel::cache::LockTimeout` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/struct.LockTimeout.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#463)

[laravel](../index.md)::[cache](index.md)

# Struct LockTimeout 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#463)

``` rust
pub struct LockTimeout { /* private fields */ }
```

The error for a lock that wasn’t free within the time [`Lock::block`](struct.Lock.md#method.block "method laravel::cache::Lock::block") waited. Match it with `error.is::<LockTimeout>()`.

When a handler returns it, the response is `423 Locked`, and the error isn’t reported. The message is for the user, so it doesn’t name the lock. Read the lock’s details with [`name`](#method.name "method laravel::cache::LockTimeout::name") and [`wait`](#method.wait "method laravel::cache::LockTimeout::wait").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LockTimeout"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#468)

### `impl LockTimeout`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#471)

#### `pub fn name(&self) -> &str`

The lock’s name, without the cache prefix.

<a id="method.wait"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#477)

#### `pub fn wait(&self) -> ExactDuration`

How long [`Lock::block`](struct.Lock.md#method.block "method laravel::cache::Lock::block") waited.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-LockTimeout"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#462)

### `impl Debug for LockTimeout`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#462)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-LockTimeout"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#482)

### `impl Display for LockTimeout`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#483)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-LockTimeout"></a>

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache/lock.rs#488)

### `impl Error for LockTimeout`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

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
