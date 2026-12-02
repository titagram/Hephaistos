> Laravel Rust 0.1.4 · `laravel::auth::social::Profile` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.Profile.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#342)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct Profile 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#342)

``` rust
pub struct Profile {
    pub id: String,
    pub name: Option<String>,
    pub nickname: Option<String>,
    pub email: Option<Email>,
    pub avatar: Option<String>,
    pub raw: Value,
}
```

The profile that a [`Driver`](trait.Driver.md "trait laravel::auth::social::Driver") reads. Social login adds the provider and the token to make the [`User`](struct.User.md "struct laravel::auth::social::User") that [`user`](fn.user.md "fn laravel::auth::social::user") returns.

<a id="fields"></a>

## Fields

<a id="structfield.id"></a>

[§](#structfield.id)`id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The user’s ID at the provider, which never changes. It’s required.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The user’s full name.

<a id="structfield.nickname"></a>

[§](#structfield.nickname)`nickname: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The user’s handle, such as a GitHub login.

<a id="structfield.email"></a>

[§](#structfield.email)`email: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Email</code>](struct.Email.md)`>`

The user’s email address. Mark it verified only when the provider says it verified the address, since [`User::verified_email`](struct.User.md#method.verified_email "method laravel::auth::social::User::verified_email") links accounts by it.

<a id="structfield.avatar"></a>

[§](#structfield.avatar)`avatar: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The URL of the user’s avatar.

<a id="structfield.raw"></a>

[§](#structfield.raw)`raw: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The profile exactly as the provider sent it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Profile"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

### `impl Clone for Profile`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Profile"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

### `impl Debug for Profile`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Profile"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

### `impl Default for Profile`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/drivers.rs#341)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
