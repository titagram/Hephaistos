> Laravel Rust 0.1.4 · `laravel::session::Identity` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/struct.Identity.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#168)

[laravel](../index.md)::[session](index.md)

# Struct Identity 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#168)

``` rust
pub struct Identity { /* private fields */ }
```

Who a session belongs to, as of the request that saves it: the client’s IP address and user agent, and the ID of the user logged in with the session.

Stores may keep this identity so users can see where they’re signed in, as the `database` driver does.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#176)

### `impl Identity`

<a id="method.ip_address"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#194)

#### `pub fn ip_address(&self) -> Option<IpAddr>`

The client’s IP address, as [`Request::ip`](../http/struct.Request.md#method.ip "method laravel::http::Request::ip") reports it. Returns `None` for an identity built without a request.

<a id="method.user_agent"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#200)

#### `pub fn user_agent(&self) -> Option<&str>`

The client’s `User-Agent` header, up to its first 500 characters. Returns `None` when the request has no such header.

<a id="method.user_id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#207)

#### `pub fn user_id(&self) -> Option<&Value>`

The ID of the user logged in with the session through the [session guard](../auth/struct.AuthConfig.md#method.session "method laravel::auth::AuthConfig::session"), as the ID serializes, such as a number or a string. Returns `None` for a guest.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl Clone for Identity`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

#### `fn clone(&self) -> Identity`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl Debug for Identity`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl Default for Identity`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

#### `fn default() -> Identity`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl Eq for Identity`

<a id="impl-PartialEq-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl PartialEq for Identity`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

#### `fn eq(&self, other: &Identity) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Identity"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#167)

### `impl StructuralPartialEq for Identity`
