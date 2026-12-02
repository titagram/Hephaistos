> Laravel Rust 0.1.4 · `laravel::auth::social::FakeUser` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.FakeUser.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#103)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct FakeUser 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#103)

``` rust
pub struct FakeUser(/* private fields */);
```

A test user for [`SocialFake::with`](struct.SocialFake.md#method.with "method laravel::auth::social::SocialFake::with"). [`User::fake`](struct.User.md#method.fake "associated function laravel::auth::social::User::fake") creates one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FakeUser"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#129)

### `impl FakeUser`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#131)

#### `pub fn name(self, name: impl Into<String>) -> Self`

Gives the test user a name.

<a id="method.raw"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#138)

#### `pub fn raw(self, raw: Value) -> Self`

Gives the test user the provider’s raw profile, such as a Google ID token’s claims, for code that reads [`User::raw`](struct.User.md#structfield.raw "field laravel::auth::social::User::raw").

<a id="method.verified_email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#144)

#### `pub fn verified_email(self, address: impl Into<String>) -> Self`

Gives the test user an email address that the provider verified.

<a id="method.unverified_email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#153)

#### `pub fn unverified_email(self, address: impl Into<String>) -> Self`

Gives the test user an email address that the provider didn’t verify.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeUser"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#101)

### `impl Clone for FakeUser`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#101)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeUser"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#101)

### `impl Debug for FakeUser`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#101)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CFakeUser%3E-for-User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#162)

### `impl From<FakeUser> for User`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#163)

#### `fn from(user: FakeUser) -> Self`

Converts to this type from the input type.
