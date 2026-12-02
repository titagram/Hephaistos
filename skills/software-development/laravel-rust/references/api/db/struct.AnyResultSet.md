> Laravel Rust 0.1.4 · `laravel::db::AnyResultSet` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.AnyResultSet.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#678)

[laravel](../index.md)::[db](index.md)

# Struct AnyResultSet 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#678)

``` rust
#[non_exhaustive]pub struct AnyResultSet {
    pub rows: Vec<AnyRow>,
    pub result: AnyQueryResult,
}
```

One result set from [`AnyQuery::select_result_sets`](enum.AnyQuery.md#method.select_result_sets "method laravel::db::AnyQuery::select_result_sets"), including sets with no rows.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.rows"></a>

[§](#structfield.rows)`rows: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>AnyRow</code>](enum.AnyRow.md)`>`

The set’s rows.

<a id="structfield.result"></a>

[§](#structfield.result)`result: `[<code>AnyQueryResult</code>](enum.AnyQueryResult.md)

The set’s affected-row count and last inserted ID.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AnyResultSet"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#676)

### `impl Debug for AnyResultSet`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/query.rs#676)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
