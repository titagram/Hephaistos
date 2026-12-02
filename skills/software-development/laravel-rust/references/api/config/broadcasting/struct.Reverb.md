> Laravel Rust 0.1.4 · `laravel::config::broadcasting::Reverb` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/broadcasting/struct.Reverb.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#127)

[laravel](../../index.md)::[config](../index.md)::[broadcasting](index.md)

# Struct Reverb 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#127)

``` rust
pub struct Reverb {
    pub app_id: String,
    pub key: String,
    pub secret: String,
    pub endpoint: String,
    pub timeout: ExactDuration,
}
```

The credentials and HTTP endpoint of a Reverb server.

[`Reverb::default`](#method.default "associated function laravel::config::broadcasting::Reverb::default") and [`Reverb::new`](#method.new "associated function laravel::config::broadcasting::Reverb::new") don’t read the environment, and the default credentials are empty. When the default connection is a Reverb connection, the application refuses to start unless the connection meets these conditions:

- Its app ID, key, and secret are set.
- Its endpoint is an HTTP or HTTPS origin.
- Its timeout is nonzero.

The `Debug` output never includes the credentials or the endpoint.

<a id="fields"></a>

## Fields

<a id="structfield.app_id"></a>

[§](#structfield.app_id)`app_id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The application ID, which may contain only ASCII letters, digits, underscores, and hyphens.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The application key that authenticates requests.

<a id="structfield.secret"></a>

[§](#structfield.secret)`secret: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The secret that signs requests.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The server’s HTTP or HTTPS origin, without a path, query, fragment, or credentials.

<a id="structfield.timeout"></a>

[§](#structfield.timeout)`timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long each request to the server may take. The default is ten seconds, and the timeout must be nonzero.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#159)

### `impl Reverb`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#162)

#### `pub fn new( app_id: impl Into<String>, key: impl Into<String>, secret: impl Into<String>, ) -> Reverb`

Returns a connection with the given credentials, the endpoint `http://localhost:8080`, and a ten-second timeout.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#176)

#### `pub fn from_env(env: &Env) -> Reverb`

Reads the connection from `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT`, and `REVERB_SCHEME`. The host defaults to `localhost`, the port to `8080`, and the scheme to `http`. You may write an IPv6 host without brackets, such as `REVERB_HOST=::1`.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#196)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> Reverb`

Sets the HTTP or HTTPS origin that events are published to.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#126)

### `impl Clone for Reverb`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#126)

#### `fn clone(&self) -> Reverb`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#147)

### `impl Debug for Reverb`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#148)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#141)

### `impl Default for Reverb`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#142)

#### `fn default() -> Reverb`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-From%3CReverb%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#109)

### `impl From<Reverb> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#110)

#### `fn from(settings: Reverb) -> ConnectionConfig`

Converts to this type from the input type.
