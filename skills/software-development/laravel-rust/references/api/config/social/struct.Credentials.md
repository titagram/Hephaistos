> Laravel Rust 0.1.4 · `laravel::config::social::Credentials` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/social/struct.Credentials.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#90)

[laravel](../../index.md)::[config](../index.md)::[social](index.md)

# Struct Credentials 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#90)

``` rust
pub struct Credentials {
    pub client_id: String,
    pub client_secret: String,
    pub redirect: Option<String>,
}
```

One provider’s OAuth client.

<a id="fields"></a>

## Fields

<a id="structfield.client_id"></a>

[§](#structfield.client_id)`client_id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The client ID, read from `{PROVIDER}_CLIENT_ID`.

<a id="structfield.client_secret"></a>

[§](#structfield.client_secret)`client_secret: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The client secret, read from `{PROVIDER}_CLIENT_SECRET`. The `Debug` output never includes it.

<a id="structfield.redirect"></a>

[§](#structfield.redirect)`redirect: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The callback URL registered with the provider, read from `{PROVIDER}_REDIRECT_URI`. A path, such as `/login/google/callback`, is relative to the application’s URL. When it’s `None`, the callback URL is `/auth/{provider}/callback`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#102)

### `impl Credentials`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#105)

#### `pub fn from_env(env: &Env, prefix: &str) -> Option<Credentials>`

Reads the client from `{prefix}_CLIENT_ID`, `{prefix}_CLIENT_SECRET`, and `{prefix}_REDIRECT_URI`, or returns `None` when the ID or secret isn’t set.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#89)

### `impl Clone for Credentials`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#89)

#### `fn clone(&self) -> Credentials`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#114)

### `impl Debug for Credentials`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#115)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
