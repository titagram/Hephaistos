> Laravel Rust 0.1.4 · `laravel::auth::EmailVerification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.EmailVerification.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#83)

[laravel](../index.md)::[auth](index.md)

# Struct EmailVerification 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#83)

``` rust
pub struct EmailVerification<U: MustVerifyEmail> { /* private fields */ }
```

Email verification for users of type `U`. It sends verification links and verifies email addresses with them.

Take `EmailVerification` as a handler argument on routes in the `web` group, where the session guard logs in users of type `U`:

``` rust
use laravel::auth::{Authenticated, EmailVerification};
use laravel::prelude::*;

async fn resend(user: Authenticated<User>, verification: EmailVerification<User>) -> laravel::Result<Redirect> {
    verification.send_link(&user).await?;

    Ok(Redirect::back().with("status", "We've sent you a new verification link."))
}

#[laravel::auth::page(verify_email)]
async fn verify(verification: EmailVerification<User>) -> laravel::Result<Redirect> {
    verification.verify().await?;

    Ok(Redirect::intended(dashboard::show, ()))
}
```

A link is a temporary signed URL that works for 60 minutes, and only while the user still has the email address it was sent to. Links aren’t stored, so sending a new link doesn’t invalidate earlier ones.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EmailVerification%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#113)

### impl\<U: [MustVerifyEmail](trait.MustVerifyEmail.md)\> [EmailVerification](struct.EmailVerification.md)\<U\>

<a id="method.send_link"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#123)

#### `pub async fn send_link(&self, user: &U) -> Result<()>`

where for\<'a\> [&amp;'a U](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](../mail/struct.Address.md)\>,

Emails the user a link that verifies their email address. Does nothing for a user who has already verified their address.

`send_link` queues a [`VerificationEmail`](struct.VerificationEmail.md "struct laravel::auth::VerificationEmail") with the user’s [`url`](#method.url "method laravel::auth::EmailVerification::url") to `mail::to(&user)`, so `&U` must convert into an [`Address`](../mail/struct.Address.md "struct laravel::mail::Address").

<a id="errors"></a>

##### [§](#errors)Errors

Fails when [`url`](#method.url "method laravel::auth::EmailVerification::url") fails, or when the email can’t be rendered or queued.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#144)

#### `pub fn url(&self, user: &U) -> Result<String>`

Returns the link that verifies the user’s email address, for an email of your own. The link opens the handler marked [`#[laravel::auth::page(verify_email)]`](attr.page.md "attr laravel::auth::page") and works for 60 minutes. It fills the route’s `{id}` and `{hash}` parameters with the user’s ID and a hash of their email address.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when no handler is marked `#[laravel::auth::page(verify_email)]`, when there’s no `APP_KEY` to sign the link with, or when the user’s ID can’t be serialized.

<a id="method.verify"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#177)

#### `pub async fn verify(&self) -> Result<U>`

Verifies the logged-in user’s email address with the link that the request opened, and returns the user. A user who already verified their email gets the same result, so opening a link twice works.

`verify` checks that the link is signed and hasn’t expired, and that it was sent to the logged-in user at their current address. It then records the verification with the provider’s [`mark_email_as_verified`](trait.UserProvider.md#method.mark_email_as_verified "method laravel::auth::UserProvider::mark_email_as_verified").

<a id="errors-2"></a>

##### [§](#errors-2)Errors

A guest gets the response that [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") gives one, so the guest returns to the link after logging in. A link that was changed, never signed, or has expired fails with a `403` [`InvalidSignature`](../url/enum.InvalidSignature.md "enum laravel::url::InvalidSignature"). A link for another user, or for an address the user no longer has, fails with a `403` [`InvalidVerificationLink`](struct.InvalidVerificationLink.md "struct laravel::auth::InvalidVerificationLink"). Also fails when the provider fails.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-EmailVerification%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#90)

### impl\<U: [MustVerifyEmail](trait.MustVerifyEmail.md)\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [EmailVerification](struct.EmailVerification.md)\<U\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#91)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequestParts%3CS%3E-for-EmailVerification%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#96)

### impl\<U: [MustVerifyEmail](trait.MustVerifyEmail.md), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html)\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [EmailVerification](struct.EmailVerification.md)\<U\>

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#97)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#99)

#### `async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self>`

Perform the extraction.
