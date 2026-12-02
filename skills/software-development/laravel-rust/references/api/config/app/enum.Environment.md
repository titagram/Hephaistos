> Laravel Rust 0.1.4 · `laravel::config::app::Environment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/app/enum.Environment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#97)

[laravel](../../index.md)::[config](../index.md)::[app](index.md)

# Enum Environment 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#97)

``` rust
pub enum Environment {
    Local,
    Testing,
    Staging,
    Production,
    Other(String),
}
```

The environment the application runs in, from `APP_ENV`.

``` rust
use laravel::config::app::Environment;

if config.app.env.is_local() {
    // ...
}

if matches!(config.app.env, Environment::Local | Environment::Staging) {
    // ...
}
```

<a id="variants"></a>

## Variants

<a id="variant.Local"></a>

### Local

`local`, for a developer’s machine.

<a id="variant.Testing"></a>

### Testing

`testing`, for the test suite.

<a id="variant.Staging"></a>

### Staging

`staging`, for a copy of production used to check a release before it ships.

<a id="variant.Production"></a>

### Production

`production`, the default.

<a id="variant.Other"></a>

### Other([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Any other name, such as `preview`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#111)

### `impl Environment`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#114)

#### `pub fn as_str(&self) -> &str`

Returns the environment’s name, as `APP_ENV` spells it.

<a id="method.is_local"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#126)

#### `pub fn is_local(&self) -> bool`

Returns whether this is [`Environment::Local`](#variant.Local "variant laravel::config::app::Environment::Local").

<a id="method.is_production"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#132)

#### `pub fn is_production(&self) -> bool`

Returns whether this is [`Environment::Production`](#variant.Production "variant laravel::config::app::Environment::Production").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl Clone for Environment`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

#### `fn clone(&self) -> Environment`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl Debug for Environment`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl Default for Environment`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

#### `fn default() -> Environment`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Display-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#154)

### `impl Display for Environment`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#155)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl Eq for Environment`

<a id="impl-FromStr-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#140)

### `impl FromStr for Environment`

Parses the known environment names, and keeps any other name as [`Environment::Other`](#variant.Other "variant laravel::config::app::Environment::Other"). Parsing never fails. Names are case-sensitive, so `Production` parses as `Environment::Other("Production")`.

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#141)

#### `type Err = !`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#143)

#### `fn from_str(name: &str) -> Result<Environment, <Environment as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-Hash-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl Hash for Environment`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl PartialEq for Environment`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

#### `fn eq(&self, other: &Environment) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Environment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#96)

### `impl StructuralPartialEq for Environment`
