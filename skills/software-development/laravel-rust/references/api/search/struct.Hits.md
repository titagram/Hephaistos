> Laravel Rust 0.1.4 · `laravel::search::Hits` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Hits.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#134)

[laravel](../index.md)::[search](index.md)

# Struct Hits 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#134)

``` rust
#[non_exhaustive]pub struct Hits {
    pub keys: Vec<Value>,
    pub total: u64,
    pub raw: Value,
}
```

What an engine found: the keys in its order, how many documents match in all, and its whole response.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.keys"></a>

[§](#structfield.keys)`keys: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The keys of the documents found, in the engine’s order. A key may be the text of an integer key, such as `"5"`, as some engines store keys.

<a id="structfield.total"></a>

[§](#structfield.total)`total: `[<code>u64</code>](https://doc.rust-lang.org/nightly/std/primitive.u64.html)

How many documents match in all, of which `keys` is one window.

<a id="structfield.raw"></a>

[§](#structfield.raw)`raw: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The engine’s response, which `raw()` returns.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Hits"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#144)

### `impl Hits`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#147)

#### `pub const fn new(keys: Vec<Value>, total: u64) -> Hits`

Hits with `keys` and the `total` that match, and no response.

<a id="method.raw"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#157)

#### `pub fn raw(self, raw: Value) -> Hits`

The same hits with the engine’s response, which `raw()` returns.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Hits"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

### `impl Clone for Hits`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

#### `fn clone(&self) -> Hits`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Hits"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

### `impl Debug for Hits`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Hits"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

### `impl PartialEq for Hits`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

#### `fn eq(&self, other: &Hits) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Hits"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#132)

### `impl StructuralPartialEq for Hits`
