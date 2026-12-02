> Laravel Rust 0.1.4 · `laravel::config::hashing::Hashing` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/hashing/struct.Hashing.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#20)

[laravel](../../index.md)::[config](../index.md)::[hashing](index.md)

# Struct Hashing 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#20)

``` rust
pub struct Hashing {
    pub rounds: u32,
}
```

The cost of password hashing.

[`Hashing::from_env`](#method.from_env "associated function laravel::config::hashing::Hashing::from_env") reads the section from the environment:

``` rust
use laravel::config::Env;
use laravel::config::hashing::Hashing;

let hashing = Hashing::from_env(&Env::from_iter([("BCRYPT_ROUNDS", "13")]));

assert_eq!(hashing.rounds, 13);
```

<a id="fields"></a>

## Fields

<a id="structfield.rounds"></a>

[§](#structfield.rounds)`rounds: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

The bcrypt cost, read from `BCRYPT_ROUNDS`. Each extra round doubles the time a hash takes. The rounds must be between 4 and 31. A value outside that range stops the application from starting, whether it comes from `BCRYPT_ROUNDS` or from code.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl Hashing`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

#### `pub fn from_env(env: &Env) -> Hashing`

Read the section from the environment, starting from its defaults.

| Field    | Variable                  | Default |
|----------|---------------------------|---------|
| `rounds` | read by `rounds_from_env` | `12`    |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl Clone for Hashing`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

#### `fn clone(&self) -> Hashing`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl Debug for Hashing`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl Default for Hashing`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

#### `fn default() -> Hashing`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl Eq for Hashing`

<a id="impl-PartialEq-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl PartialEq for Hashing`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

#### `fn eq(&self, other: &Hashing) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Hashing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/hashing.rs#19)

### `impl StructuralPartialEq for Hashing`
