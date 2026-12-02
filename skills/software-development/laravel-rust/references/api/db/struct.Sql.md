> Laravel Rust 0.1.4 · `laravel::db::Sql` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Sql.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#20)

[laravel](../index.md)::[db](index.md)

# Struct Sql 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#20)

``` rust
pub struct Sql { /* private fields */ }
```

The SQL text of a query and its bindings in placeholder order, which [`Builder::to_sql`](struct.Builder.md#method.to_sql "method laravel::db::Builder::to_sql") returns.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#25)

### `impl Sql`

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#28)

#### `pub fn text(&self) -> &str`

Return the SQL text, with the connection’s placeholders, such as `$1` on PostgreSQL.

<a id="method.bindings"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#34)

#### `pub fn bindings(&self) -> &[Value<'static>]`

Return the bound values, in placeholder order.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#19)

### `impl Clone for Sql`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#19)

#### `fn clone(&self) -> Sql`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sql"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#19)

### `impl Debug for Sql`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/compile.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
