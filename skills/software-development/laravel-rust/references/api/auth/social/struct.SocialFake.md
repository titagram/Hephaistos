> Laravel Rust 0.1.4 · `laravel::auth::social::SocialFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.SocialFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#47)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct SocialFake 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#47)

``` rust
pub struct SocialFake { /* private fields */ }
```

An active social login fake, with assertions. [`fake()`](fn.fake.md "fn laravel::auth::social::fake") returns one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SocialFake"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#51)

### `impl SocialFake`

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#53)

#### `pub fn with(self, provider: impl Into<Provider>, user: impl Into<User>) -> Self`

Logs in as this user with the provider. The user’s `provider` becomes `provider`.

<a id="method.denied"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#65)

#### `pub fn denied(self, provider: impl Into<Provider>) -> Self`

Makes [`user`](fn.user.md "fn laravel::auth::social::user") fail with [`Error::Denied`](enum.Error.md#variant.Denied "variant laravel::auth::social::Error::Denied") for the provider, as when the user cancels the login.

<a id="method.assert_redirected"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#76)

#### `pub fn assert_redirected(&self, provider: impl Into<Provider>)`

Asserts that [`redirect`](fn.redirect.md "fn laravel::auth::social::redirect") sent the user to the provider.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when no redirect went to the provider.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-SocialFake"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#92)

### `impl Debug for SocialFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#93)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
