> Laravel Rust 0.1.4 · `laravel::auth::PendingAttempt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.PendingAttempt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#800)

[laravel](../index.md)::[auth](index.md)

# Struct PendingAttempt 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#800)

``` rust
pub struct PendingAttempt<'a, U>where
    U: Authenticatable,{ /* private fields */ }
```

A pending login attempt that [`Auth::attempt`](struct.Auth.md#method.attempt "method laravel::auth::Auth::attempt") returns. Await it to check the credentials and log the user in.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#816)

### impl\<U\> [PendingAttempt](struct.PendingAttempt.md)\<'\_, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.remember"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#820)

#### `pub fn remember(self, remember: bool) -> PendingAttempt<'_, U>`

Sets whether to also remember the user with a cookie, so they stay logged in after the session ends. With `true`, the encrypted `remember_web` cookie lasts 400 days and holds the user’s remember token. `false` is the default.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#807)

### impl\<U\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingAttempt](struct.PendingAttempt.md)\<'\_, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#808)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#826)

### impl\<'a, U\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingAttempt](struct.PendingAttempt.md)\<'a, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#827)

#### `type Output = Result<U, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#828)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<U, Error>> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#830)

#### `fn into_future(self) -> <PendingAttempt<'a, U> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
