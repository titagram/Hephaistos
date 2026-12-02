> Laravel Rust 0.1.4 · `laravel::config::features::Features` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/features/struct.Features.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#12)

[laravel](../../index.md)::[config](../index.md)::[features](index.md)

# Struct Features 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#12)

``` rust
pub struct Features {
    pub store: Store,
    pub connection: Option<String>,
    pub table: String,
}
```

Where feature flag values are stored.

[`Features::from_env`](#method.from_env "associated function laravel::config::features::Features::from_env") reads the section from the environment. Read it as `laravel::config().features`.

<a id="fields"></a>

## Fields

<a id="structfield.store"></a>

[§](#structfield.store)`store: `[<code>Store</code>](enum.Store.md)

Where feature values are stored, read from `FEATURE_STORE`. The default is `database`, or `memory` when the `database` Cargo feature is off.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The database connection the `database` store uses. `None` uses the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table the `database` store uses, optionally qualified by its schema, such as `app.features`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl Features`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

#### `pub fn from_env(env: &Env) -> Features`

Read the section from the environment, starting from its defaults.

| Field        | Variable                | Default            |
|--------------|-------------------------|--------------------|
| `store`      | `FEATURE_STORE`         | `Store::default()` |
| `connection` | `DB_FEATURE_CONNECTION` | none               |
| `table`      | `DB_FEATURE_TABLE`      | `features`         |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl Clone for Features`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

#### `fn clone(&self) -> Features`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl Debug for Features`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl Default for Features`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

#### `fn default() -> Features`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl Eq for Features`

<a id="impl-PartialEq-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl PartialEq for Features`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

#### `fn eq(&self, other: &Features) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Features"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/features.rs#11)

### `impl StructuralPartialEq for Features`
