> Laravel Rust 0.1.4 · `laravel::auth` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/mod.rs#1)

[laravel](../index.md)

# Module auth 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/mod.rs#1)

Authentication: logging users in and out, and checking what they may do.

Most applications let users log in and keep some pages for them alone. This module logs users in with the session, protects routes, resets passwords, verifies email addresses, and checks [policies](attr.policy.md "attr laravel::auth::policy") before a user acts on a record. The [authentication guide](../../manual/authentication.md) and the [authorization guide](../../manual/authorization.md) walk through each part.

Your application tells Laravel how to find its users with a [`UserProvider`](trait.UserProvider.md "trait laravel::auth::UserProvider"), and derives [`Authenticatable`](trait.Authenticatable.md "trait laravel::auth::Authenticatable") for its user type. For a [model](../model/index.md "mod laravel::model") user, the provider is [`model::Users`](../model/struct.Users.md "struct laravel::model::Users"). Otherwise, implement the trait for a service, such as a `Users` repository. Register the session guard for them in `src/app.rs`:

``` rust
laravel::Application::configure().with_auth(|auth, _| {
    auth.session::<Users>();
});
```

Mark the handlers of the login page, the password reset page, and the home page of logged-in users with [`#[laravel::auth::page(..)]`](attr.page.md "attr laravel::auth::page"), so authentication knows where to send users.

Then take [`Auth`](struct.Auth.md "struct laravel::auth::Auth") as a handler argument to log users in and out, and protect routes with the [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") middleware. [`Passwords`](struct.Passwords.md "struct laravel::auth::Passwords") sends password reset links and resets passwords. [`EmailVerification`](struct.EmailVerification.md "struct laravel::auth::EmailVerification") sends email verification links and verifies emails, and [`RequireVerifiedEmail`](struct.RequireVerifiedEmail.md "struct laravel::auth::RequireVerifiedEmail") keeps users who haven’t verified their email out of routes.

To authenticate requests by something other than the session, such as an API key, implement [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") and protect routes with [`Authenticate::via`](struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via").

<a id="modules"></a>

## Modules

[social](social/index.md)  
Social login, which lets users log in with their Google, GitHub, or Microsoft account, or with any OAuth 2.0 provider that the application adds with [`Drivers::extend`](social/struct.Drivers.md#method.extend "method laravel::auth::social::Drivers::extend").

<a id="structs"></a>

## Structs

[Access](struct.Access.md)  
A policy’s decision, including the response that a denial produces.

[Auth](struct.Auth.md)  
The current request’s authentication for users of type `U`. Clones share the same state.

[AuthConfig](struct.AuthConfig.md)  
The application’s session guard and its pages, which [`with_auth`](../foundation/struct.ApplicationBuilder.md#method.with_auth) registers.

[Authenticate](struct.Authenticate.md)  
Middleware that lets through only users the session guard logged in.

[AuthenticateVia](struct.AuthenticateVia.md)  
Lets through only requests that a [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") authenticates. See [`Authenticate::via`](struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via").

[Authenticated](struct.Authenticated.md)  
The logged-in user, for handlers that only logged-in users should reach. `Authenticated` dereferences to the user.

[EmailVerification](struct.EmailVerification.md)  
Email verification for users of type `U`. It sends verification links and verifies email addresses with them.

[InvalidVerificationLink](struct.InvalidVerificationLink.md)  
The error for a verification link that was sent to another user, or to an address the logged-in user no longer has. [`EmailVerification::verify`](struct.EmailVerification.md#method.verify "method laravel::auth::EmailVerification::verify") fails with this error and a `403`.

[Passwords](struct.Passwords.md)  
Password resets for users of type `U`. It sends reset links and resets passwords with the tokens in those links.

[PendingAttempt](struct.PendingAttempt.md)  
A pending login attempt that [`Auth::attempt`](struct.Auth.md#method.attempt "method laravel::auth::Auth::attempt") returns. Await it to check the credentials and log the user in.

[PendingLogin](struct.PendingLogin.md)  
A pending login that [`Auth::login`](struct.Auth.md#method.login "method laravel::auth::Auth::login") returns. Await it to log the user in.

[RedirectIfAuthenticated](struct.RedirectIfAuthenticated.md)  
Middleware that redirects users whom the session guard logged in to the handler marked [`#[laravel::auth::page(home)]`](attr.page.md "attr laravel::auth::page"), or to `/` when no handler has that mark. Use it on pages that only guests need, such as the login page.

[RememberToken](struct.RememberToken.md)  
A user’s remember token, such as the value of a user’s `remember_token` column.

[RequireVerifiedEmail](struct.RequireVerifiedEmail.md)  
Middleware that lets through only users who have verified their email address. Users whose type doesn’t derive [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail") always get through.

[ResetPasswordEmail](struct.ResetPasswordEmail.md)  
The email that [`Passwords::send_reset_link`](struct.Passwords.md#method.send_reset_link "method laravel::auth::Passwords::send_reset_link") queues. It shows a button that opens `url`, and says how long the link works.

[VerificationEmail](struct.VerificationEmail.md)  
The email that [`EmailVerification::send_link`](struct.EmailVerification.md#method.send_link "method laravel::auth::EmailVerification::send_link") queues. It shows a button that opens `url`, and says how long the link works.

<a id="traits"></a>

## Traits

[Ability](trait.Ability.md)  
A policy method that [`can`](trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") and [`authorize`](trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") check for a `U`, with the method’s other arguments as `Args`.

[Authenticatable](trait.Authenticatable.md)  
A user that can log in.

[Authorizable](trait.Authorizable.md)  
A type whose abilities [policies](attr.policy.md "attr laravel::auth::policy") check, such as your user type.

[Decision](trait.Decision.md)  
What a [policy](attr.policy.md "attr laravel::auth::policy") method returns: `bool`, [`Access`](struct.Access.md "struct laravel::auth::Access"), or a `laravel::Result` of either.

[MustVerifyEmail](trait.MustVerifyEmail.md)  
A user who verifies their email address before using parts of the application.

[RequestGuard](trait.RequestGuard.md)  
Authenticates a request by the credentials it carries, such as an API key in its `Authorization` header, without a session.

[UserProvider](trait.UserProvider.md)  
Finds and updates an application’s users, for a guard.

<a id="attributes"></a>

## Attribute Macros

[page](attr.page.md)  
Marks a handler as a page that authentication sends users to.

[policy](attr.policy.md)  
Turns an `impl` block’s methods into a policy’s abilities, which [`can`](trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") and [`authorize`](trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") check.

<a id="derives"></a>

## Derive Macros

[Authenticatable](derive.Authenticatable.md)  
Derives [`Authenticatable`](trait.Authenticatable.md "trait laravel::auth::Authenticatable") from a user’s `id`, `password`, and `remember_token` fields. The trait’s docs describe the field types and `#[auth(..)]` markers.

[MustVerifyEmail](derive.MustVerifyEmail.md)  
Derives [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail") from a user’s `email` and `email_verified_at` fields. The trait’s docs describe the field types and `#[auth(..)]` markers.
