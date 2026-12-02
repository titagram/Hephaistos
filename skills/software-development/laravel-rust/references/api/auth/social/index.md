> Laravel Rust 0.1.4 · `laravel::auth::social` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#1)

[laravel](../../index.md)::[auth](../index.md)

# Module social 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#1)

Social login, which lets users log in with their Google, GitHub, or Microsoft account, or with any OAuth 2.0 provider that the application adds with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::auth::social::Drivers::extend").

Many users would rather sign in with an account they already have than make a new password. This module sends them to the provider and returns their verified profile, and the [social login guide](../../../manual/social-login.md) shows how to find or create the matching user.

Set a provider’s client ID and secret, as [`config::social`](../../config/social/index.md "mod laravel::config::social") describes. Then add two routes in the `web` group, which keeps the login’s state in the session. The first route sends the user to the provider, and the second receives the user back with their profile:

``` rust
use laravel::auth::social::{self, Provider};
use laravel::http::Redirect;
use laravel::routing::Params;

pub async fn redirect(Params(provider): Params<Provider>) -> laravel::Result<Redirect> {
    social::redirect(provider)
}

pub async fn callback(Params(provider): Params<Provider>) -> laravel::Result<Redirect> {
    let profile = social::user(provider).await?;
    // Find or create the user by `profile.provider` and `profile.id`, then log them in.
    Ok(Redirect::to("/dashboard"))
}
```

The callback’s route is `/auth/{provider}/callback` unless the provider’s `*_REDIRECT_URI` names another URI. In tests, [`fake`](fn.fake.md "fn laravel::auth::social::fake") replaces the providers.

<a id="structs"></a>

## Structs

[Drivers](struct.Drivers.md)  
The providers that users can log in with, by name. `google`, `github`, and `microsoft` are registered already, and you may add your own:

[Email](struct.Email.md)  
An email address, and whether the provider verified that the user owns it.

[FakeUser](struct.FakeUser.md)  
A test user for [`SocialFake::with`](struct.SocialFake.md#method.with "method laravel::auth::social::SocialFake::with"). [`User::fake`](struct.User.md#method.fake "associated function laravel::auth::social::User::fake") creates one.

[PendingRedirect](struct.PendingRedirect.md)  
A pending redirect to a provider, with its scopes and parameters. [`provider`](fn.provider.md "fn laravel::auth::social::provider") returns one.

[Profile](struct.Profile.md)  
The profile that a [`Driver`](trait.Driver.md "trait laravel::auth::social::Driver") reads. Social login adds the provider and the token to make the [`User`](struct.User.md "struct laravel::auth::social::User") that [`user`](fn.user.md "fn laravel::auth::social::user") returns.

[Provider](struct.Provider.md)  
The name of a provider that users can log in with, such as `google` or `gitlab`.

[SocialFake](struct.SocialFake.md)  
An active social login fake, with assertions. [`fake()`](fn.fake.md "fn laravel::auth::social::fake") returns one.

[Token](struct.Token.md)  
The tokens that the provider issued. Debug output never includes them, but serialized output does, so [encrypt](../../crypt/fn.encrypt.md "fn laravel::crypt::encrypt") a token before you store it.

[Tokens](struct.Tokens.md)  
The tokens that the provider issued for a login, which [`Driver::user`](trait.Driver.md#tymethod.user "method laravel::auth::social::Driver::user") reads the profile with.

[User](struct.User.md)  
The profile of a user who logged in with a provider.

<a id="enums"></a>

## Enums

[Error](enum.Error.md)  
Why a social login failed. When returned with `?`, each variant responds with its own status.

<a id="traits"></a>

## Traits

[Driver](trait.Driver.md)  
How users log in with one provider: where to send them, where to exchange the callback’s code, and how to read their profile. Register a driver under a provider name with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::auth::social::Drivers::extend").

<a id="functions"></a>

## Functions

[fake](fn.fake.md)  
Replaces the providers in tests. [`redirect`](fn.redirect.md "fn laravel::auth::social::redirect") records the provider and sends the user to `https://social.fake/{provider}/authorize`, and [`user`](fn.user.md "fn laravel::auth::social::user") returns the user given to [`with`](struct.SocialFake.md#method.with "method laravel::auth::social::SocialFake::with"), without a session or credentials.

[provider](fn.provider.md)  
Starts a redirect to the provider with more scopes or authorization parameters.

[redirect](fn.redirect.md)  
Sends the user to the provider to log in, with the provider’s default scopes. For an Inertia visit, such as one from a `<Link>`, it responds with a `409` and `X-Inertia-Location`, so that the browser goes to the provider with a full page load.

[user](fn.user.md)  
Returns the profile of the user that the provider sent back, on the callback route. Each login’s callback works once.
