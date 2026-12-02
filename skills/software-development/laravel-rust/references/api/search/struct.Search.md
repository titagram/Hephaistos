> Laravel Rust 0.1.4 · `laravel::search::Search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Search.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#66)

[laravel](../index.md)::[search](index.md)

# Struct Search 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#66)

``` rust
#[non_exhaustive]pub struct Search {
    pub terms: String,
    pub ranking: Ranking,
    pub filters: Vec<Filter>,
    pub sort: Vec<Sort>,
    pub offset: u64,
    pub limit: Option<u64>,
    pub count: bool,
    pub options: Map<String, Value>,
}
```

What a search asks an engine: the terms, how to rank the matches, the filters, the orders, a window of results, and the engine’s own options.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.terms"></a>

[§](#structfield.terms)`terms: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The terms to match. Blank terms, which only a text search has, match every document.

<a id="structfield.ranking"></a>

[§](#structfield.ranking)`ranking: `[<code>Ranking</code>](enum.Ranking.md)

Whether the search matches the terms as text, by meaning, or both.

<a id="structfield.filters"></a>

[§](#structfield.filters)`filters: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Filter</code>](struct.Filter.md)`>`

The filters, each of which a document must pass.

<a id="structfield.sort"></a>

[§](#structfield.sort)`sort: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Sort</code>](struct.Sort.md)`>`

The orders, first to last. Without them, the engine ranks by relevance. A semantic or hybrid search has none, because similarity is its order.

<a id="structfield.offset"></a>

[§](#structfield.offset)`offset: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

How many results to skip.

<a id="structfield.limit"></a>

[§](#structfield.limit)`limit: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)`>`

How many results to return, or `None` for the first 1,000.

<a id="structfield.count"></a>

[§](#structfield.count)`count: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the caller reads [`Hits::total`](struct.Hits.md#structfield.total "field laravel::search::Hits::total"), as `paginate` does. An engine that counts with a second request, such as Turbopuffer, skips it otherwise and reports how many keys it found.

<a id="structfield.options"></a>

[§](#structfield.options)`options: `[<code>Map</code>](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/map/struct.Map.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The options that `options(..)` gave, which an engine merges into its request.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

### `impl Clone for Search`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

#### `fn clone(&self) -> Search`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

### `impl Debug for Search`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

### `impl PartialEq for Search`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

#### `fn eq(&self, other: &Search) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#64)

### `impl StructuralPartialEq for Search`
