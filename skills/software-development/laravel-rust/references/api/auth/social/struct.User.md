> Laravel Rust 0.1.4 · `laravel::auth::social::User` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.User.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#182)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct User 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#182)

``` rust
pub struct User {
    pub provider: Provider,
    pub id: String,
    pub name: Option<String>,
    pub nickname: Option<String>,
    pub email: Option<Email>,
    pub avatar: Option<String>,
    pub token: Token,
    pub raw: Value,
}
```

The profile of a user who logged in with a provider.

<a id="fields"></a>

## Fields

<a id="structfield.provider"></a>

[§](#structfield.provider)`provider: `[<code>Provider</code>](struct.Provider.md)

The provider the user logged in with.

<a id="structfield.id"></a>

[§](#structfield.id)`id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The user’s ID at the provider, which never changes. Look users up by this ID together with `provider`.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The user’s full name.

<a id="structfield.nickname"></a>

[§](#structfield.nickname)`nickname: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The user’s handle, such as a GitHub login.

<a id="structfield.email"></a>

[§](#structfield.email)`email: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Email</code>](struct.Email.md)`>`

The user’s email address.

<a id="structfield.avatar"></a>

[§](#structfield.avatar)`avatar: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The URL of the user’s avatar.

<a id="structfield.token"></a>

[§](#structfield.token)`token: `[<code>Token</code>](struct.Token.md)

The access token, for calling the provider’s API as the user.

<a id="structfield.raw"></a>

[§](#structfield.raw)`raw: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The profile exactly as the provider sent it: the ID token’s claims for Google and Microsoft, the `/user` response for GitHub, or what a [`Driver`](trait.Driver.md "trait laravel::auth::social::Driver") put in [`Profile::raw`](struct.Profile.md#structfield.raw "field laravel::auth::social::Profile::raw").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#105)

### `impl User`

<a id="method.fake"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#110)

#### `pub fn fake(id: impl Into<String>) -> FakeUser`

Creates a test user with this ID, for [`SocialFake::with`](struct.SocialFake.md#method.with "method laravel::auth::social::SocialFake::with"). Its access token is `fake-token`. It has no name or email until [`FakeUser::name`](struct.FakeUser.md#method.name "method laravel::auth::social::FakeUser::name"), [`FakeUser::verified_email`](struct.FakeUser.md#method.verified_email "method laravel::auth::social::FakeUser::verified_email"), or [`FakeUser::unverified_email`](struct.FakeUser.md#method.unverified_email "method laravel::auth::social::FakeUser::unverified_email") adds them, and its `raw` profile is `null` until [`FakeUser::raw`](struct.FakeUser.md#method.raw "method laravel::auth::social::FakeUser::raw") sets it.

<a id="impl-User-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#204)

### `impl User`

<a id="method.verified_email"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#207)

#### `pub fn verified_email(&self) -> Option<&str>`

The user’s email address, or `None` unless the provider verified that the user owns it. Match existing accounts by this address, never by an unverified one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#181)

### `impl Clone for User`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#181)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#181)

### `impl Debug for User`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#181)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CFakeUser%3E-for-User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#162)

### `impl From<FakeUser> for User`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#163)

#### `fn from(user: FakeUser) -> Self`

Converts to this type from the input type.
