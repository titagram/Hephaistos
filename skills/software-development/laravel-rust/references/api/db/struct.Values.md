> Laravel Rust 0.1.4 · `laravel::db::Values` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Values.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2038)

[laravel](../index.md)::[db](index.md)

# Struct Values 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2038)

``` rust
pub struct Values(/* private fields */);
```

Column names and the values to write to them, in order. Build them with `values!` or with [`Values::set`](#method.set "method laravel::db::Values::set").

``` rust
use laravel::db::{Values, col};

let values = Values::new().set("name", "Taylor").set("votes", col("votes") + 1);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2040)

### `impl Values`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2043)

#### `pub fn new() -> Values`

Return an empty set of values.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2050)

#### `pub fn set(self, column: impl AsRef<str>, value: impl IntoExpr) -> Values`

Set `column` to `value`, replacing any earlier value for the same column. In an update, a JSON path such as `"options->theme"` sets one key inside a JSON column.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

### `impl Clone for Values`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

#### `fn clone(&self) -> Values`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

### `impl Debug for Values`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

### `impl Default for Values`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2037)

#### `fn default() -> Values`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoRows-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1289)

### `impl IntoRows for Values`

<a id="method.into_rows"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1290)

#### `fn into_rows(self) -> Vec<Values>`

Return the rows to insert.

<a id="impl-IntoUpdates-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1333)

### `impl IntoUpdates for Values`

<a id="method.into_updates"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1334)

#### `fn into_updates(self) -> Values`

Return the values to set.
