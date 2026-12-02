> Laravel Rust 0.1.4 · `laravel::config::workflow::DatabaseStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/workflow/struct.DatabaseStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#179)

[laravel](../../index.md)::[config](../index.md)::[workflow](index.md)

# Struct DatabaseStore 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#179)

``` rust
pub struct DatabaseStore {
    pub connection: Option<String>,
    pub runs_table: String,
    pub steps_table: String,
    pub waits_table: String,
    pub resumes_table: String,
    pub attributes_table: String,
}
```

A store that keeps runs in the `workflow_runs`, `workflow_steps`, `workflow_waits`, `workflow_resumes`, and `workflow_attributes` tables, with the `database` driver.

Table names may contain only letters, digits, and underscores, and may be qualified by a schema. A store without a `connection` uses the default connection.

``` rust
use laravel::config::workflow::DatabaseStore;

let store = DatabaseStore::new().connection("workflows");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The name of the database connection, or `None` for the default connection.

<a id="structfield.runs_table"></a>

[§](#structfield.runs_table)`runs_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of runs, optionally qualified by its schema.

<a id="structfield.steps_table"></a>

[§](#structfield.steps_table)`steps_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of each run’s recorded steps, sleeps, and waits.

<a id="structfield.waits_table"></a>

[§](#structfield.waits_table)`waits_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of the tokens that runs are waiting for.

<a id="structfield.resumes_table"></a>

[§](#structfield.resumes_table)`resumes_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of the values that resumes gave each token.

<a id="structfield.attributes_table"></a>

[§](#structfield.attributes_table)`attributes_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of each run’s attributes.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#194)

### `impl DatabaseStore`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#198)

#### `pub fn new() -> DatabaseStore`

Returns a store that uses the default database connection and the `workflow_runs`, `workflow_steps`, `workflow_waits`, `workflow_resumes`, and `workflow_attributes` tables.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#211)

#### `pub fn from_env(env: &Env) -> DatabaseStore`

Returns a store that reads `DB_WORKFLOW_CONNECTION`. When the variable isn’t set, the store uses the default connection.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#222)

#### `pub fn connection(self, name: impl Into<String>) -> DatabaseStore`

Sets the named database connection to use instead of the default connection.

<a id="method.tables"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#229)

#### `pub fn tables( self, runs: impl Into<String>, steps: impl Into<String>, waits: impl Into<String>, resumes: impl Into<String>, attributes: impl Into<String>, ) -> DatabaseStore`

Sets the tables, each optionally qualified by its schema.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

### `impl Clone for DatabaseStore`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

#### `fn clone(&self) -> DatabaseStore`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

### `impl Debug for DatabaseStore`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#246)

### `impl Default for DatabaseStore`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#247)

#### `fn default() -> DatabaseStore`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

### `impl Eq for DatabaseStore`

<a id="impl-From%3CDatabaseStore%3E-for-StoreConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#252)

### `impl From<DatabaseStore> for StoreConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#253)

#### `fn from(store: DatabaseStore) -> StoreConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

### `impl PartialEq for DatabaseStore`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

#### `fn eq(&self, other: &DatabaseStore) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-DatabaseStore"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/workflow.rs#178)

### `impl StructuralPartialEq for DatabaseStore`
