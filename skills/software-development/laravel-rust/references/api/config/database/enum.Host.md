> Laravel Rust 0.1.4 · `laravel::config::database::Host` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/enum.Host.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#602)

[laravel](../../index.md)::[config](../index.md)::[database](index.md)

# Enum Host 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#602)

``` rust
pub enum Host {
    Address(String),
    Url(String),
}
```

One host of an [`Endpoint`](struct.Endpoint.md "struct laravel::config::database::Endpoint").

The `Debug` output redacts URLs, which may contain credentials.

<a id="variants"></a>

## Variants

<a id="variant.Address"></a>

### Address([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A PostgreSQL or MySQL host, with an optional port, such as `replica-1`, `10.0.0.6:5432`, or `[::1]:5432`. It replaces the source’s host and keeps the source’s credentials, database, and options, and its port when the address has none.

<a id="variant.Url"></a>

### Url([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A URL to connect to instead of the source, such as a URL with different credentials.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#601)

### `impl Clone for Host`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#601)

#### `fn clone(&self) -> Host`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#611)

### `impl Debug for Host`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#612)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
