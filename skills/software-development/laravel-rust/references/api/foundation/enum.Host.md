> Laravel Rust 0.1.4 · `laravel::foundation::Host` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/enum.Host.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#25)

[laravel](../index.md)::[foundation](index.md)

# Enum Host 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#25)

``` rust
pub enum Host {
    Server,
    Worker {
        connection: String,
        queues: Vec<String>,
    },
    Command(String),
}
```

The kind of process that runs the application: the server, a queue worker, or a long-running command that runs [ticks](../task/struct.Ticks.md "struct laravel::task::Ticks").

Read it anywhere in the application with \[`host`\], or from code that holds the application with `Application::host`. A tick’s [`when`](../task/struct.Tick.md#method.when "method laravel::task::Tick::when") condition receives it.

``` rust
use laravel::foundation::{self, Host};

match foundation::host() {
    Some(Host::Server) => {}
    Some(Host::Worker { connection, queues }) => {}
    Some(Host::Command(name)) => {}
    None => {} // A one-off command, or a test.
}

if foundation::host().is_some_and(|host| host.is_worker()) {
    // ...
}
```

<a id="variants"></a>

## Variants

<a id="variant.Server"></a>

### Server

The `serve` command, or `Application::serve`.

<a id="variant.Worker"></a>

### Worker

The `queue:work` command.

<a id="variant.Worker.fields"></a>

#### Fields

<a id="variant.Worker.field.connection"></a>

[§](#variant.Worker.field.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue connection the worker processes, such as `redis`.

<a id="variant.Worker.field.queues"></a>

[§](#variant.Worker.field.queues)`queues: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The queues the worker processes, in priority order.

<a id="variant.Command"></a>

### Command([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A command with the `with_ticks` option of [`command`](../console/attr.command.md), such as `feeds:watch`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#40)

### `impl Host`

<a id="method.is_server"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#43)

#### `pub const fn is_server(&self) -> bool`

Whether the process is the server.

<a id="method.is_worker"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#49)

#### `pub const fn is_worker(&self) -> bool`

Whether the process is a queue worker, for any connection and queues.

<a id="method.is_command"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#55)

#### `pub const fn is_command(&self) -> bool`

Whether the process is a long-running command that runs ticks, whatever its name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

### `impl Clone for Host`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

#### `fn clone(&self) -> Host`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

### `impl Debug for Host`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

### `impl Eq for Host`

<a id="impl-PartialEq-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

### `impl PartialEq for Host`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

#### `fn eq(&self, other: &Host) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/foundation/hosting.rs#24)

### `impl StructuralPartialEq for Host`
