> Laravel Rust 0.1.4 · `laravel::auth::social::Tokens` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.Tokens.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#230)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct Tokens 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#230)

``` rust
pub struct Tokens<'a> { /* private fields */ }
```

The tokens that the provider issued for a login, which [`Driver::user`](trait.Driver.md#tymethod.user "method laravel::auth::social::Driver::user") reads the profile with.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#244)

### `impl Tokens<'_>`

<a id="method.access_token"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#247)

#### `pub fn access_token(&self) -> &str`

The access token, for calling the provider’s API as the user.

<a id="method.id_token"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#261)

#### `pub fn id_token(&self) -> Result<Value, Error>`

The claims of the OpenID Connect ID token that came with the access token, after checking that the token is for this application’s client ID.

The token came straight from the token endpoint over TLS, so OpenID Connect Core 3.1.3.7 waives its signature check. Check the issuer (`iss`) yourself.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`Error::Provider`](enum.Error.md#variant.Provider "variant laravel::auth::social::Error::Provider") when the response has no ID token, the token can’t be read, or its audience (`aud`) is another client.

<a id="method.user_info"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#299)

#### `pub async fn user_info(&self, url: impl Into<String>) -> Result<Profile, Error>`

Reads the profile from an OpenID Connect user info endpoint, such as GitLab’s, Okta’s, or Keycloak’s. `sub` becomes the profile’s `id`, `preferred_username` its `nickname`, and `picture` its `avatar`, and `name`, `email`, and `email_verified` fill the fields of the same names. `raw` holds every claim. These endpoints return the standard claims only when the login asks for the `openid` scope.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails with [`Error::Provider`](enum.Error.md#variant.Provider "variant laravel::auth::social::Error::Provider") when the endpoint can’t be reached, refuses the access token, or doesn’t return a JSON object.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#236)

### `impl Debug for Tokens<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#237)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
