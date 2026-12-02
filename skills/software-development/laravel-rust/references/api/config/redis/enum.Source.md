> Laravel Rust 0.1.4 · `laravel::config::redis::Source` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/redis/enum.Source.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#224)

[laravel](../../index.md)::[config](../index.md)::[redis](index.md)

# Enum Source 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#224)

``` rust
#[non_exhaustive]pub enum Source {
    Url(String),
    Cluster(Vec<String>),
}
```

What a Redis connection connects to: one server, or a cluster.

``` rust
use laravel::config::redis::{ConnectionConfig, Source};

let mut connection = ConnectionConfig::new("redis://127.0.0.1:6379");
connection.source = Source::Url("rediss://app:secret@redis.internal:6380".into());
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Url"></a>

### Url([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

One server’s URL, including any credentials.

<a id="variant.Cluster"></a>

### Cluster([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>)

The URLs of some of a cluster’s nodes. The client discovers the rest of the cluster from these nodes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#222)

### `impl Clone for Source`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#222)

#### `fn clone(&self) -> Source`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#232)

### `impl Debug for Source`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/redis.rs#233)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
