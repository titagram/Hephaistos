> Laravel Rust 0.1.4 · `laravel::auth::Auth` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.Auth.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#178)

[laravel](../index.md)::[auth](index.md)

# Struct Auth 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#178)

``` rust
pub struct Auth<U>(/* private fields */)
where
    U: Authenticatable;
```

The current request’s authentication for users of type `U`. Clones share the same state.

Take `Auth` as a handler or middleware argument on routes in the `web` group:

``` rust
use laravel::auth::Auth;

async fn home(auth: Auth<User>) -> laravel::Result<String> {
    Ok(match auth.user().await? {
        Some(user) => format!("Hello, {}!", user.name),
        None => "Hello, guest!".to_owned(),
    })
}
```

A handler that only logged-in users reach can take [`Authenticated`](struct.Authenticated.md "struct laravel::prelude::Authenticated") instead.

`Auth` loads the user once per request, from the session or, failing that, from a remember cookie. A session or remember cookie created before the user’s password changed doesn’t log them in, so changing a password logs the user out on every other device.

On a route that [`Authenticate::via`](struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via") protects, the user is the one that the route’s [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") authenticated. On such a route, when `U` isn’t the session guard’s user type, the methods that use the session, such as `login` and `logout`, fail.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Auth%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#305)

### impl\<U\> [Auth](struct.Auth.md)\<U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.user"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#377)

#### `pub async fn user(&self) -> Result<Option<U>, Error>`

The logged-in user, or `None` for a guest.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the [`UserProvider`](trait.UserProvider.md "trait laravel::auth::UserProvider") fails. Also fails when the session can’t be regenerated after a remember cookie logs the user in, or can’t be invalidated after a password change logs the user out.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#397)

#### `pub async fn id(&self) -> Result<Option<<U as Authenticatable>::Id>, Error>`

The logged-in user’s ID, or `None` for a guest.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when [`user`](#method.user "method laravel::auth::Auth::user") fails.

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#406)

#### `pub async fn check(&self) -> Result<bool, Error>`

Whether a user is logged in.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails as [`user`](#method.user "method laravel::auth::Auth::user") does.

<a id="method.can"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#417)

#### `pub async fn can<Args, M>( &self, ability: impl Ability<U, Args, M>, args: Args, ) -> Result<bool, Error>`

where Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Whether the policy method allows the logged-in user to perform the action, checked the way [`Authorizable::can`](trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") checks it. A guest is denied unless the method takes an `Option<&User>`.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when [`user`](#method.user "method laravel::auth::Auth::user") fails or the policy method fails.

<a id="method.authorize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#429)

#### `pub async fn authorize<Args, M>( &self, ability: impl Ability<U, Args, M>, args: Args, ) -> Result<(), Error>`

where Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Returns `Ok` when the policy method allows the logged-in user to perform the action, as [`Authorizable::authorize`](trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") does. A guest gets a `403` unless the method takes an `Option<&User>`.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns the denial’s HTTP error when the policy denies the action. Also fails when [`user`](#method.user "method laravel::auth::Auth::user") fails or the policy method fails.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#449)

#### `pub async fn validate( &self, login: &str, password: &Password, ) -> Result<Option<U>, Error>`

Checks a login and password without logging the user in, and returns the matching user. Returns `None` when the provider doesn’t find a user for `login`, the user has no password, or the password doesn’t match.

A failed check takes the same time whether or not the user exists. When the user’s password hash [needs rehashing](../hash/fn.needs_rehash.md "fn laravel::hash::needs_rehash"), `validate` stores a new hash and finds the user again so that the returned user has it.

Use `validate` when you want to decide what a failed login does yourself. To check the credentials and log the user in, use [`attempt`](#method.attempt "method laravel::auth::Auth::attempt").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the provider fails, or when the new hash can’t be created or stored. Fails with a `500` when the request has no session guard for `U`, such as on a route without a session or a route whose user came from a [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard").

<a id="method.login"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#484)

#### `pub fn login<'a>(&'a self, user: &'a U) -> PendingLogin<'a, U>`

Logs a user in. The session gets a new ID, which prevents session fixation, and stores the user. Call [`remember`](struct.PendingLogin.md#method.remember "method laravel::auth::PendingLogin::remember") to also keep the user logged in with a cookie.

``` rust
auth.login(&user).remember(true).await?;
```

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when the session can’t be regenerated or a remember token can’t be stored. A remember cookie needs the `EncryptCookies` middleware, which the `web` group includes. Fails with a `500` when the request has no session guard for `U`, as [`validate`](#method.validate "method laravel::auth::Auth::validate") does.

<a id="method.attempt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#510)

#### `pub fn attempt<'a>( &'a self, login: &'a str, password: &'a Password, ) -> PendingAttempt<'a, U>`

Checks a login and password as [`validate`](#method.validate "method laravel::auth::Auth::validate") does, logs the matching user in, and returns the user. Call [`remember`](struct.PendingAttempt.md#method.remember "method laravel::auth::PendingAttempt::remember") to also keep the user logged in with a cookie.

``` rust
auth.attempt("taylor@example.com", &password).remember(true).await?;
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

When no user matches, fails with a validation error that puts “These credentials do not match our records.” on the user type’s [`LOGIN_FIELD`](trait.Authenticatable.md#associatedconstant.LOGIN_FIELD "associated constant laravel::auth::Authenticatable::LOGIN_FIELD"), such as `email`. A browser is redirected back to the form with the error and its input, and a JSON client gets a `422`. Also fails when [`validate`](#method.validate "method laravel::auth::Auth::validate") or [`login`](#method.login "method laravel::auth::Auth::login") fails.

<a id="method.logout"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#528)

#### `pub async fn logout(&self) -> Result<(), Error>`

Logs the user out. `logout` removes the remember cookie and gives the user a new remember token, which also invalidates their remember cookies on other devices. It then removes the session’s data and gives the session a new ID and CSRF token.

<a id="errors-8"></a>

##### [§](#errors-8)Errors

Fails when the provider can’t store the new remember token, or the session can’t be invalidated. Fails with a `500` when the request has no session guard for `U`, as [`validate`](#method.validate "method laravel::auth::Auth::validate") does.

<a id="method.check_password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#559)

#### `pub async fn check_password(&self, password: &Password) -> Result<bool, Error>`

Whether the password matches the logged-in user’s password, such as the value of a “current password” field. Returns `false` for a guest or a user without a password.

<a id="errors-9"></a>

##### [§](#errors-9)Errors

Fails when [`user`](#method.user "method laravel::auth::Auth::user") fails.

<a id="method.update_password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#590)

#### `pub async fn update_password(&self, password: &Password) -> Result<(), Error>`

Hashes a new password for the logged-in user and stores it through the provider. Sessions and remember cookies on the user’s other devices stop working, and the current session continues with a new ID. The `database` and `memory` session drivers also delete the user’s other stored sessions. With other drivers, those sessions remain stored until they expire.

``` rust
if !auth.check_password(&current).await? {
    laravel::validation::invalid!(current_password => "The password is incorrect.");
}

auth.update_password(&new).await?;
```

<a id="errors-10"></a>

##### [§](#errors-10)Errors

A guest gets the response that [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") gives one. Fails when the password can’t be hashed, such as a password over [`MAX_PASSWORD_BYTES`](../hash/constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"), or when the provider fails. Fails with a `500` when the request has no session guard for `U`, as [`validate`](#method.validate "method laravel::auth::Auth::validate") does.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Auth%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#232)

### impl\<U\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Auth](struct.Auth.md)\<U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#233)

#### `fn clone(&self) -> Auth<U>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Auth%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#238)

### impl\<U\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Auth](struct.Auth.md)\<U\>

where U: [Authenticatable](trait.Authenticatable.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#239)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequestParts%3CS%3E-for-Auth%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#244)

### impl\<U, S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Auth](struct.Auth.md)\<U\>

where U: [Authenticatable](trait.Authenticatable.md), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#245)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#247)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Auth<U>, Error>`

Perform the extraction.
