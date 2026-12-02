> Laravel Rust 0.1.4 · `laravel::auth::Passwords` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.Passwords.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#84)

[laravel](../index.md)::[auth](index.md)

# Struct Passwords 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#84)

``` rust
pub struct Passwords<U: Authenticatable> { /* private fields */ }
```

Password resets for users of type `U`. It sends reset links and resets passwords with the tokens in those links.

Take `Passwords` as a handler argument on routes in the `web` group. It uses the [`UserProvider`](trait.UserProvider.md "trait laravel::auth::UserProvider") of the session guard for `U`, which [`with_auth`](../foundation/struct.ApplicationBuilder.md#method.with_auth "method laravel::foundation::ApplicationBuilder::with_auth") registers:

``` rust
use laravel::auth::Passwords;
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
struct ForgotPassword {
    #[validate(required)]
    email: String,
}

async fn send_reset_link(passwords: Passwords<User>, Valid(form): Valid<ForgotPassword>) -> laravel::Result<Redirect> {
    passwords.send_reset_link(&form.email).await?;

    Ok(Redirect::back().with("status", "If that email has an account, we've sent it a reset link."))
}
```

The cache’s default store keeps the tokens as keyed hashes. A link works once, for up to 60 minutes, and a new link replaces the old one. Every server must share the store, so the `memory` store doesn’t work behind a load balancer, and the `discard` store doesn’t work at all. Clearing the cache deletes every outstanding token.

The hashes are keyed with `APP_KEY`. Tokens created before you rotate the key keep working while the old key is in `APP_PREVIOUS_KEYS`. The reset page’s path holds the token, so the request log records a token that works until it’s used or expires.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Passwords%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#129)

### impl\<U: [Authenticatable](trait.Authenticatable.md)\> [Passwords](struct.Passwords.md)\<U\>

<a id="method.send_reset_link"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#151)

#### `pub async fn send_reset_link(&self, email: &str) -> Result<()>`

where for\<'a\> [&amp;'a U](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](../mail/struct.Address.md)\>,

Emails a reset link to the user who logs in as `email`, if that user exists.

The link opens the handler marked [`#[laravel::auth::page(reset_password)]`](attr.page.md "attr laravel::auth::page"), with the token as the route’s `{token}` parameter and `email` in the query string. `send_reset_link` queues a [`ResetPasswordEmail`](struct.ResetPasswordEmail.md "struct laravel::auth::ResetPasswordEmail") to `mail::to(&user)`, so `&U` must convert into an [`Address`](../mail/struct.Address.md "struct laravel::mail::Address"). The queue keeps the email encrypted, and the response doesn’t wait for the mail provider.

It does nothing when the provider’s [`find_for_login`](trait.UserProvider.md#tymethod.find_for_login "method laravel::auth::UserProvider::find_for_login") doesn’t find the user, or when the user was sent a link in the last 60 seconds. It returns the same result in every case, so the response doesn’t reveal who has an account. A new link replaces the user’s previous link, so only the newest link works.

To build the link or the email yourself, use [`send_reset_link_with`](#method.send_reset_link_with "method laravel::auth::Passwords::send_reset_link_with").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when no handler is marked `#[laravel::auth::page(reset_password)]`, when the provider or the cache fails, or when rendering or queueing the email fails. If the email fails, this method deletes the token, so the user can ask for a new link right away.

<a id="method.send_reset_link_with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#188)

#### `pub async fn send_reset_link_with<F, Fut>( &self, email: &str, send: F, ) -> Result<()>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(U, [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Creates a reset token for the user who logs in as `email`, and passes the user and the token to `send`, which emails the user a link containing the token and `email`. Use it instead of [`send_reset_link`](#method.send_reset_link "method laravel::auth::Passwords::send_reset_link") to build the link yourself or to send an email of your own.

The token works only with this `email`, so put `email` in the link exactly as it was given here. A link stops working when the user’s email changes. `send` isn’t called in the cases where [`send_reset_link`](#method.send_reset_link "method laravel::auth::Passwords::send_reset_link") sends nothing.

The token is the secret that resets the password. Queue the email with `mail::to(&user).queue(..)`, which keeps the email encrypted in the queue, so the response doesn’t wait for the mail provider. Don’t put the token in a job of your own, because the queue stores other jobs’ payloads unencrypted.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the provider or the cache fails, or with `send`’s error. If `send` fails, this method deletes the token, so the user can ask for a new link right away.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#235)

#### `pub async fn validate(&self, email: &str, token: &str) -> Result<Option<U>>`

Returns the user who logs in as `email`, if `token` is their current reset token and was sent for `email`. Returns `None` when the provider doesn’t find the user, or when the token is wrong, used, replaced, older than 60 minutes, or was sent for another email.

`validate` doesn’t use up the token. Use it when you want to decide what a failed reset does yourself, such as showing an expired-link page before the user types a new password.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the provider or the cache fails.

<a id="method.reset"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#268)

#### `pub async fn reset( &self, email: &str, token: &str, password: &Password, ) -> Result<U>`

Resets the password of the user who logs in as `email`, if `token` is their current reset token as [`validate`](#method.validate "method laravel::auth::Passwords::validate") checks it, and returns the user.

`reset` hashes the password and deletes the token, so the link works once. It then stores the hash with the provider’s [`update_password`](trait.UserProvider.md#tymethod.update_password "method laravel::auth::UserProvider::update_password"). The new hash logs the user out of every session and remember cookie. The `database` and `memory` session drivers also delete the user’s stored sessions.

`reset` doesn’t log the user in. To log them in, pass the returned user to [`Auth::login`](struct.Auth.md#method.login "method laravel::auth::Auth::login").

<a id="errors-3"></a>

##### [§](#errors-3)Errors

When the token is invalid, fails with a validation error that puts “This password reset token is invalid.” on the `email` field. The token stays in place, so a wrong guess doesn’t cancel the user’s link. A browser is redirected back to the form with the error and its input, and a JSON client gets a `422`.

Also fails when the password can’t be hashed, such as a password over [`MAX_PASSWORD_BYTES`](../hash/constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"), or when the provider or the cache fails. The token is deleted before the provider stores the hash, so if storing fails, the user needs a new link.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Passwords%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#102)

### impl\<U: [Authenticatable](trait.Authenticatable.md)\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Passwords](struct.Passwords.md)\<U\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#103)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequestParts%3CS%3E-for-Passwords%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#108)

### impl\<U: [Authenticatable](trait.Authenticatable.md), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Passwords](struct.Passwords.md)\<U\>

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#109)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#111)

#### `async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self>`

Perform the extraction.
