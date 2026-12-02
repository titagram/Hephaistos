> Laravel Rust 0.1.4 · `laravel::config::server::Server` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/server/struct.Server.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#15)

[laravel](../../index.md)::[config](../index.md)::[server](index.md)

# Struct Server 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#15)

``` rust
pub struct Server {
    pub host: String,
    pub port: u16,
    pub shutdown_timeout: ExactDuration,
    pub max_connections: usize,
    pub max_file_uploads: usize,
    pub max_input_vars: usize,
}
```

The address the server listens on, its request limits, and how it shuts down.

[`Server::from_env`](#method.from_env "associated function laravel::config::server::Server::from_env") reads the section from the environment. On [Laravel Cloud](https://cloud.laravel.com), whose pods are IPv6-only, the server listens on `::` and on the port in Cloud’s `PORT` variable, unless `SERVER_HOST` or `SERVER_PORT` is set.

<a id="fields"></a>

## Fields

<a id="structfield.host"></a>

[§](#structfield.host)`host: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The address to listen on, read from `SERVER_HOST`. Set it to `0.0.0.0` to listen on every interface, as a container needs. On Laravel Cloud, the default is `::`.

<a id="structfield.port"></a>

[§](#structfield.port)`port: `[<code>u16</code>](https://doc.rust-lang.org/nightly/std/primitive.u16.html)

The port to listen on, read from `SERVER_PORT`. On Laravel Cloud, the default is the value of `PORT`.

<a id="structfield.shutdown_timeout"></a>

[§](#structfield.shutdown_timeout)`shutdown_timeout: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long requests in progress may take to finish after the server receives a signal to stop. Keep it under your platform’s own limit, such as Kubernetes’ 30-second grace period.

<a id="structfield.max_connections"></a>

[§](#structfield.max_connections)`max_connections: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

How many connections the server holds open at once, or `0` for no limit. Past the limit, new connections wait to be accepted until an open one closes. A connection serves one request at a time, so the limit also caps how many requests run at once, and the memory they use.

<a id="structfield.max_file_uploads"></a>

[§](#structfield.max_file_uploads)`max_file_uploads: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

How many files one request may upload. The body limit caps the total size of the files but not their number, and the server writes each upload to a temporary file. A request with more files fails with a `413` response.

<a id="structfield.max_input_vars"></a>

[§](#structfield.max_input_vars)`max_input_vars: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

How many fields, not counting files, one URL-encoded or multipart form may send. A request with more fields fails with a `413` response.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl Server`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

#### `pub fn from_env(env: &Env) -> Server`

Read the section from the environment, starting from its defaults.

| Field              | Variable                              | Default      |
|--------------------|---------------------------------------|--------------|
| `host`             | read by `host_from_env`               | `127.0.0.1`  |
| `port`             | read by `port_from_env`               | `8000`       |
| `shutdown_timeout` | `SERVER_SHUTDOWN_TIMEOUT`, in seconds | `20` seconds |
| `max_connections`  | `SERVER_MAX_CONNECTIONS`              | `8192`       |
| `max_file_uploads` | `SERVER_MAX_FILE_UPLOADS`             | `20`         |
| `max_input_vars`   | `SERVER_MAX_INPUT_VARS`               | `1000`       |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl Clone for Server`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

#### `fn clone(&self) -> Server`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl Debug for Server`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl Default for Server`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

#### `fn default() -> Server`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl Eq for Server`

<a id="impl-PartialEq-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl PartialEq for Server`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

#### `fn eq(&self, other: &Server) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/server.rs#14)

### `impl StructuralPartialEq for Server`
