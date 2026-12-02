> Laravel Rust 0.1.4 · `laravel::auth::social::PendingRedirect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.PendingRedirect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#335)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct PendingRedirect 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#335)

``` rust
pub struct PendingRedirect { /* private fields */ }
```

A pending redirect to a provider, with its scopes and parameters. [`provider`](fn.provider.md "fn laravel::auth::social::provider") returns one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingRedirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#341)

### `impl PendingRedirect`

<a id="method.scopes"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#343)

#### `pub fn scopes<S: Into<String>>( self, scopes: impl IntoIterator<Item = S>, ) -> Self`

Asks for these scopes in addition to the provider’s defaults.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#355)

#### `pub fn with<K: Into<String>, V: Into<String>>( self, parameters: impl IntoIterator<Item = (K, V)>, ) -> Self`

Adds parameters to the authorization URL, such as `prompt` or `login_hint`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when social login sets a parameter itself: `client_id`, `redirect_uri`, `response_type`, `scope`, `state`, `code_challenge`, or `code_challenge_method`.

<a id="method.redirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#379)

#### `pub fn redirect(self) -> Result<Redirect>`

Sends the user to the provider to log in.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when [`redirect`](fn.redirect.md "fn laravel::auth::social::redirect") would fail.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PendingRedirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#333)

### `impl Clone for PendingRedirect`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#333)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PendingRedirect"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#333)

### `impl Debug for PendingRedirect`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#333)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
