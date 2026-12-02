> Laravel Rust 0.1.4 · `laravel::auth::PendingLogin` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.PendingLogin.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#764)

[laravel](../index.md)::[auth](index.md)

# Struct PendingLogin 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#764)

``` rust
pub struct PendingLogin<'a, U>where
    U: Authenticatable,{ /* private fields */ }
```

A pending login that [`Auth::login`](struct.Auth.md#method.login "method laravel::auth::Auth::login") returns. Await it to log the user in.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#778)

### impl\<U\> [PendingLogin](struct.PendingLogin.md)\<'\_, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.remember"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#782)

#### `pub fn remember(self, remember: bool) -> PendingLogin<'_, U>`

Sets whether to also remember the user with a cookie, so they stay logged in after the session ends. With `true`, the encrypted `remember_web` cookie lasts 400 days and holds the user’s remember token. `false` is the default.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#770)

### impl\<U\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingLogin](struct.PendingLogin.md)\<'\_, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#771)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#788)

### impl\<'a, U\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingLogin](struct.PendingLogin.md)\<'a, U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#789)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#790)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<(), Error>> + Send + 'a>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#792)

#### `fn into_future(self) -> <PendingLogin<'a, U> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
