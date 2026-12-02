> Laravel Rust 0.1.4 · `laravel::auth::social::Driver` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/trait.Driver.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#47)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Trait Driver 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#47)

``` rust
pub trait Driver:
    Send
    + Sync
    + 'static {
    // Required methods
    fn authorize_url(&self) -> String;
    fn token_url(&self) -> String;
    fn scopes(&self) -> &[&str];
    fn user(
        &self,
        tokens: &Tokens<'_>,
    ) -> impl Future<Output = Result<Profile, Error>> + Send;
}
```

How users log in with one provider: where to send them, where to exchange the callback’s code, and how to read their profile. Register a driver under a provider name with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::auth::social::Drivers::extend").

Social login runs the rest of the login for every driver. It sends the user to [`authorize_url`](#tymethod.authorize_url "method laravel::auth::social::Driver::authorize_url") with a random state and a PKCE challenge, checks the callback against the session, and exchanges the code at [`token_url`](#tymethod.token_url "method laravel::auth::social::Driver::token_url"), sending the client ID and secret in the form. Then it calls [`user`](#tymethod.user "method laravel::auth::social::Driver::user") with the tokens, and adds the provider’s name and the token to the profile it returns.

``` rust
use laravel::auth::social::{self, Driver, Profile, Tokens};

struct GitLab;

impl Driver for GitLab {
    fn authorize_url(&self) -> String {
        "https://gitlab.com/oauth/authorize".to_owned()
    }

    fn token_url(&self) -> String {
        "https://gitlab.com/oauth/token".to_owned()
    }

    fn scopes(&self) -> &[&str] {
        &["openid", "profile", "email"]
    }

    async fn user(&self, tokens: &Tokens<'_>) -> Result<Profile, social::Error> {
        tokens.user_info("https://gitlab.com/oauth/userinfo").await
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.authorize_url"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#50)

#### `fn authorize_url(&self) -> String`

The URL where the provider asks the user to approve the application. It may have query parameters of its own.

<a id="tymethod.token_url"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#53)

#### `fn token_url(&self) -> String`

The URL where social login exchanges the callback’s code for tokens.

<a id="tymethod.scopes"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#57)

#### `fn scopes(&self) -> &[&str]`

The scopes that every login asks for. [`PendingRedirect::scopes`](struct.PendingRedirect.md#method.scopes "method laravel::auth::social::PendingRedirect::scopes") adds to these.

<a id="tymethod.user"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#65)

#### `fn user( &self, tokens: &Tokens<'_>, ) -> impl Future<Output = Result<Profile, Error>> + Send`

Reads the user’s profile, from the ID token in `tokens` or from the provider’s API.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`Error::Provider`](enum.Error.md#variant.Provider "variant laravel::auth::social::Error::Provider") when the provider can’t be reached or its response can’t be trusted. A profile without an ID fails the login the same way.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
