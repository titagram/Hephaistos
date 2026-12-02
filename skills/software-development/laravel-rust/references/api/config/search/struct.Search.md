> Laravel Rust 0.1.4 · `laravel::config::search::Search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/search/struct.Search.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#37)

[laravel](../../index.md)::[config](../index.md)::[search](index.md)

# Struct Search 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#37)

``` rust
pub struct Search {
    pub engine: EngineConfig,
    pub prefix: String,
    pub queue: bool,
    pub debounce_for: ExactDuration,
    pub max_wait: ExactDuration,
}
```

The search engine, the prefix of its index names, and how model writes reach the index.

| Field          | Variable                                       | Default    |
|----------------|------------------------------------------------|------------|
| `engine`       | `SEARCH_ENGINE` and the engine’s own variables | `database` |
| `prefix`       | `SEARCH_PREFIX`                                | No prefix  |
| `queue`        | `SEARCH_QUEUE`                                 | `false`    |
| `debounce_for` |                                                | 5 seconds  |
| `max_wait`     |                                                | 1 minute   |

Read it as `laravel::config().section::<Search>()`. To change it in code, write a config file that returns it:

``` rust
use laravel::config::search::Search;
use laravel::config::{self, Env};
use laravel::time::ToSpan;

#[config::section]
fn search(env: &Env) -> Search {
    Search {
        debounce_for: 10.seconds().into(),
        ..Search::from_env(env)
    }
}
```

<a id="fields"></a>

## Fields

<a id="structfield.engine"></a>

[§](#structfield.engine)`engine: `[<code>EngineConfig</code>](enum.EngineConfig.md)

The engine that holds the index, read from `SEARCH_ENGINE` and the engine’s own variables.

<a id="structfield.prefix"></a>

[§](#structfield.prefix)`prefix: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The text before each index’s name, such as `staging_`, read from `SEARCH_PREFIX`. A row’s sync lock and debounce ID use the prefixed name too, so applications with different prefixes can share a cache.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether a model write syncs the index from a queued job instead of during the write, read from `SEARCH_QUEUE`.

<a id="structfield.debounce_for"></a>

[§](#structfield.debounce_for)`debounce_for: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long a queued sync of a row waits for more writes of the row before it runs.

<a id="structfield.max_wait"></a>

[§](#structfield.max_wait)`max_wait: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long a queued sync of a row may wait while the row keeps changing.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#65)

### `impl Search`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#69)

#### `pub fn from_env(env: &Env) -> Search`

Read the section from `SEARCH_ENGINE`, `SEARCH_PREFIX`, `SEARCH_QUEUE`, and the chosen engine’s variables, starting from its defaults.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

### `impl Clone for Search`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

#### `fn clone(&self) -> Search`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

### `impl Debug for Search`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#53)

### `impl Default for Search`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#54)

#### `fn default() -> Search`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

### `impl Eq for Search`

<a id="impl-PartialEq-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

### `impl PartialEq for Search`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

#### `fn eq(&self, other: &Search) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/config.rs#36)

### `impl StructuralPartialEq for Search`
