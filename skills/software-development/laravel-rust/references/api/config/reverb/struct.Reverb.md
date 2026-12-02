> Laravel Rust 0.1.4 · `laravel::config::reverb::Reverb` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/struct.Reverb.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#21)

[laravel](../../index.md)::[config](../index.md)::[reverb](index.md)

# Struct Reverb 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#21)

``` rust
pub struct Reverb {
    pub host: String,
    pub port: u16,
    pub path: String,
    pub max_request_size: usize,
    pub tls: Option<Tls>,
    pub apps: Vec<App>,
}
```

The Reverb server that `reverb:start` runs: the address it listens on and the applications it serves.

[`Reverb::from_env`](#method.from_env "associated function laravel::config::reverb::Reverb::from_env") reads one application from the same `REVERB_APP_ID`, `REVERB_APP_KEY`, and `REVERB_APP_SECRET` variables that the `reverb` [broadcast connection](../broadcasting/index.md "mod laravel::config::broadcasting") publishes with, so the two agree without more configuration. The server listens on `REVERB_SERVER_HOST` and `REVERB_SERVER_PORT`, which are separate from `REVERB_HOST` and `REVERB_PORT`, the address the application and browsers connect to.

<a id="fields"></a>

## Fields

<a id="structfield.host"></a>

[§](#structfield.host)`host: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The address to listen on, read from `REVERB_SERVER_HOST`.

<a id="structfield.port"></a>

[§](#structfield.port)`port: `[<code>u16</code>](https://doc.rust-lang.org/nightly/std/primitive.u16.html)

The port to listen on, read from `REVERB_SERVER_PORT`.

<a id="structfield.path"></a>

[§](#structfield.path)`path: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

A path that prefixes every route, such as `/reverb`, read from `REVERB_SERVER_PATH`. The default is no prefix.

<a id="structfield.max_request_size"></a>

[§](#structfield.max_request_size)`max_request_size: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

The largest HTTP request body the server accepts, in bytes, read from `REVERB_MAX_REQUEST_SIZE`. A larger request fails with a `413` response.

<a id="structfield.tls"></a>

[§](#structfield.tls)`tls: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Tls</code>](struct.Tls.md)`>`

The certificate to serve `wss://` and `https://` with, read from `REVERB_SERVER_TLS_CERT` and `REVERB_SERVER_TLS_KEY`. `None`, the default, serves plain `ws://` and `http://`.

<a id="structfield.apps"></a>

[§](#structfield.apps)`apps: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>App</code>](struct.App.md)`>`

The applications the server accepts connections and events for. `from_env` reads one application when `REVERB_APP_ID` is set, and none otherwise.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

### `impl Reverb`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

#### `pub fn from_env(env: &Env) -> Reverb`

Read the section from the environment, starting from its defaults.

| Field              | Variable                  | Default            |
|--------------------|---------------------------|--------------------|
| `host`             | `REVERB_SERVER_HOST`      | `0.0.0.0`          |
| `port`             | `REVERB_SERVER_PORT`      | `8080`             |
| `path`             | `REVERB_SERVER_PATH`      | the type’s default |
| `max_request_size` | `REVERB_MAX_REQUEST_SIZE` | `10_000`           |
| `tls`              | read by `tls_from_env`    | none               |
| `apps`             | read by `apps_from_env`   | none               |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

### `impl Clone for Reverb`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

#### `fn clone(&self) -> Reverb`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

### `impl Debug for Reverb`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Reverb"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

### `impl Default for Reverb`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#20)

#### `fn default() -> Reverb`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
