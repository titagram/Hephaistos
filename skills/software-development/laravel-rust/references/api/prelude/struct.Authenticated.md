> Laravel Rust 0.1.4 · `laravel::prelude::Authenticated` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Authenticated.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#283)

[laravel](../index.md)::[prelude](index.md)

# Struct Authenticated 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#283)

``` rust
pub struct Authenticated<U>(pub U);
```

The logged-in user, for handlers that only logged-in users should reach. `Authenticated` dereferences to the user.

A guest gets the same response that [`Authenticate`](../auth/struct.Authenticate.md "struct laravel::auth::Authenticate") gives one. A browser is redirected to the [login page](../auth/attr.page.md "attr laravel::auth::page"), and the session remembers the page it asked for so that [`Redirect::intended`](../http/struct.Redirect.md#method.intended "associated function laravel::http::Redirect::intended") can return to it. A request that expects JSON, or any request in an application without a login page, gets a `401`.

The extractor rejects a guest with a [`laravel::Error`](../struct.Error.md "struct laravel::Error") that renders as that response, so your own extractors can build on it with `?`.

``` rust
use laravel::auth::Authenticated;

async fn dashboard(user: Authenticated<User>) -> String {
    format!("Hello, {}!", user.name)
}
```

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: U`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#282)

### impl\<U\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Authenticated](../auth/struct.Authenticated.md)\<U\>

where U: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#282)

#### `fn clone(&self) -> Authenticated<U>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#282)

### impl\<U\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Authenticated](../auth/struct.Authenticated.md)\<U\>

where U: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#282)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#285)

### impl\<U\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Authenticated](../auth/struct.Authenticated.md)\<U\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#286)

#### `type Target = U`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#288)

#### `fn deref(&self) -> &U`

Dereferences the value.

<a id="impl-FromRequestParts%3CS%3E-for-Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#293)

### impl\<U, S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Authenticated](../auth/struct.Authenticated.md)\<U\>

where U: [Authenticatable](../auth/trait.Authenticatable.md), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#294)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#296)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Authenticated<U>, Error>`

Perform the extraction.

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#861)

### impl\<'a, N\> [Notifiables](../notification/trait.Notifiables.md)\<'a, N\> for &'a [Authenticated](../auth/struct.Authenticated.md)\<N\>

Converts an [`Authenticated`](../auth/struct.Authenticated.md "struct laravel::prelude::Authenticated") user into notifiables through the inner user, so that a handler can write `notification::to(&user)`.

<a id="method.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#862)

#### `fn into_notifiables(self) -> Vec<&'a N>`

The notifiables, in order.

<a id="impl-Recipients-for-%26Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#850)

### impl\<'a, U\> [Recipients](../mail/trait.Recipients.md) for &'a [Authenticated](../auth/struct.Authenticated.md)\<U\>

where [&amp;'a U](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](../mail/struct.Address.md)\>,

Converts an [`Authenticated`](../auth/struct.Authenticated.md "struct laravel::prelude::Authenticated") user into mail recipients through the user type’s own conversion, so that a handler can write `mail::to(&user)`.

<a id="method.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#854)

#### `fn into_addresses(self) -> Vec<Address>`

Returns the recipients’ addresses.
