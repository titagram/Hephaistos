> Laravel Rust 0.1.4 · `laravel::config::inertia::Inertia` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/inertia/struct.Inertia.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#9)

[laravel](../../index.md)::[config](../index.md)::[inertia](index.md)

# Struct Inertia 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#9)

``` rust
pub struct Inertia {
    pub ssr: bool,
}
```

Inertia server-side rendering.

[`Inertia::from_env`](#method.from_env "associated function laravel::config::inertia::Inertia::from_env") reads the section from the environment. Needs the `inertia` feature.

<a id="fields"></a>

## Fields

<a id="structfield.ssr"></a>

[§](#structfield.ssr)`ssr: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether pages are rendered on the server. While the Vite dev server runs, Vite renders them. Otherwise, `bootstrap/ssr/app.js` renders them.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl Inertia`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

#### `pub fn from_env(env: &Env) -> Inertia`

Read the section from the environment, starting from its defaults.

| Field | Variable      | Default |
|-------|---------------|---------|
| `ssr` | `INERTIA_SSR` | `false` |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl Clone for Inertia`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

#### `fn clone(&self) -> Inertia`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl Debug for Inertia`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl Default for Inertia`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

#### `fn default() -> Inertia`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl Eq for Inertia`

<a id="impl-PartialEq-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl PartialEq for Inertia`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

#### `fn eq(&self, other: &Inertia) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Inertia"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/inertia.rs#8)

### `impl StructuralPartialEq for Inertia`
