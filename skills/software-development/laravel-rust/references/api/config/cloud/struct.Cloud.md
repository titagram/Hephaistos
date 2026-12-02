> Laravel Rust 0.1.4 · `laravel::config::cloud::Cloud` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cloud/struct.Cloud.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#16)

[laravel](../../index.md)::[config](../index.md)::[cloud](index.md)

# Struct Cloud 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#16)

``` rust
pub struct Cloud {
    pub socket: String,
}
```

Where the application sends Laravel Cloud its log lines and events.

Laravel Cloud sets these variables, so an application doesn’t set them itself.

| Field    | Variable                   | Default                       |
|----------|----------------------------|-------------------------------|
| `socket` | `LARAVEL_CLOUD_LOG_SOCKET` | `unix:///tmp/cloud-init.sock` |

The [`laravel-cloud-socket`](../logging/struct.LogChannel.md#method.laravel_cloud_socket "associated function laravel::config::logging::LogChannel::laravel_cloud_socket") log channel writes JSON log lines to this socket.

<a id="fields"></a>

## Fields

<a id="structfield.socket"></a>

[§](#structfield.socket)`socket: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The socket where Laravel Cloud receives log lines and events, such as `unix:///tmp/cloud-init.sock` or `tcp://127.0.0.1:9000`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl Cloud`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

#### `pub fn from_env(env: &Env) -> Cloud`

Read the section from the environment, starting from its defaults.

| Field    | Variable                   | Default                       |
|----------|----------------------------|-------------------------------|
| `socket` | `LARAVEL_CLOUD_LOG_SOCKET` | `unix:///tmp/cloud-init.sock` |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl Clone for Cloud`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

#### `fn clone(&self) -> Cloud`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl Debug for Cloud`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl Default for Cloud`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

#### `fn default() -> Cloud`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl Eq for Cloud`

<a id="impl-PartialEq-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl PartialEq for Cloud`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

#### `fn eq(&self, other: &Cloud) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Cloud"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cloud.rs#15)

### `impl StructuralPartialEq for Cloud`
