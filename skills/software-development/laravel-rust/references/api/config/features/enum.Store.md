> Laravel Rust 0.1.4 · `laravel::config::features::Store` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/features/enum.Store.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#38)

[laravel](../../index.md)::[config](../index.md)::[features](index.md)

# Enum Store 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#38)

``` rust
pub enum Store {
    Memory,
    Database,
    Custom(String),
}
```

Where feature values are stored.

Store names are case-insensitive. Any name other than `memory` and `database` selects a store registered through [`Drivers`](../../feature/struct.Drivers.md). An empty name fails to parse.

``` rust
use laravel::config::features::Store;

assert_eq!("Redis".parse::<Store>()?, Store::Custom("redis".to_owned()));
```

<a id="variants"></a>

## Variants

<a id="variant.Memory"></a>

### Memory

Stores values in the application’s memory. Values are lost when the application stops, so use it for tests and local development. It’s the default when the `database` Cargo feature is off, so an application without a database still starts.

<a id="variant.Database"></a>

### Database

Stores values in the [`Features::table`](struct.Features.md#structfield.table "field laravel::config::features::Features::table") table, on the [`Features::connection`](struct.Features.md#structfield.connection "field laravel::config::features::Features::connection") database connection. It’s the default when the `database` Cargo feature is on.

<a id="variant.Custom"></a>

### Custom([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Stores values in a store that the application or a package registers.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl Clone for Store`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

#### `fn clone(&self) -> Store`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl Debug for Store`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl Default for Store`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

#### `fn default() -> Store`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl Eq for Store`

<a id="impl-FromStr-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#52)

### `impl FromStr for Store`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#53)

#### `type Err = UnknownValue`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#55)

#### `fn from_str(value: &str) -> Result<Store, <Store as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl PartialEq for Store`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

#### `fn eq(&self, other: &Store) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Store"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#37)

### `impl StructuralPartialEq for Store`
