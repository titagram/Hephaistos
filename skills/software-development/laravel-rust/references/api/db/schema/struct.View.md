> Laravel Rust 0.1.4 · `laravel::db::schema::View` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.View.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#72)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct View 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#72)

``` rust
#[non_exhaustive]pub struct View {
    pub name: String,
    pub schema: String,
    pub definition: String,
}
```

A view that [`Schema::views`](struct.Schema.md#method.views "method laravel::db::schema::Schema::views") returns.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The view’s name.

<a id="structfield.schema"></a>

[§](#structfield.schema)`schema: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The PostgreSQL schema, or the MySQL or MariaDB database, that holds the view. On SQLite, it is `main`.

<a id="structfield.definition"></a>

[§](#structfield.definition)`definition: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The query that the view runs, as the database reports it. SQLite reports the whole `create view` statement.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

### `impl Clone for View`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

#### `fn clone(&self) -> View`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

### `impl Debug for View`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

### `impl Eq for View`

<a id="impl-PartialEq-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

### `impl PartialEq for View`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

#### `fn eq(&self, other: &View) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-View"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/inspect.rs#70)

### `impl StructuralPartialEq for View`
