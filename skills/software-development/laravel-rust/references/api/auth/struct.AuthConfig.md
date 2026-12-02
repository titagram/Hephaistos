> Laravel Rust 0.1.4 · `laravel::auth::AuthConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.AuthConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#508)

[laravel](../index.md)::[auth](index.md)

# Struct AuthConfig 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#508)

``` rust
pub struct AuthConfig { /* private fields */ }
```

The application’s session guard and its pages, which [`with_auth`](../foundation/struct.ApplicationBuilder.md#method.with_auth) registers.

An application logs users in with one session guard, for one user type. To authenticate requests some other way, such as by an API key, implement a [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") instead.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AuthConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#516)

### `impl AuthConfig`

<a id="method.session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#525)

#### `pub fn session<P>(&mut self) -> &mut AuthConfig`

where P: [UserProvider](trait.UserProvider.md),

Registers the session guard for the users that provider `P` finds. The guard logs users in with the session and can remember them with a cookie. When the user type derives [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail"), the guard also verifies their email addresses.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the application already has a session guard.

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#551)

#### `pub fn discover(&mut self, crate_name: &str) -> &mut AuthConfig`

Adds the handlers that [`#[laravel::auth::page(..)]`](attr.page.md "attr laravel::auth::page") marks in another crate, such as a package. Laravel adds the application’s `app` crate itself, and adding the same crate twice has no effect.

``` rust
laravel::Application::configure().with_auth(|auth, _| {
    auth.discover(env!("CARGO_CRATE_NAME"));
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AuthConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#587)

### `impl Debug for AuthConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#588)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-AuthConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#507)

### `impl Default for AuthConfig`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#507)

#### `fn default() -> AuthConfig`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
