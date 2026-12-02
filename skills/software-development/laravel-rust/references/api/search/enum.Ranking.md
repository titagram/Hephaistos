> Laravel Rust 0.1.4 · `laravel::search::Ranking` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/enum.Ranking.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#90)

[laravel](../index.md)::[search](index.md)

# Enum Ranking 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#90)

``` rust
#[non_exhaustive]pub enum Ranking {
    Text,
    Semantic {
        vector: Option<Vector>,
        min_similarity: Option<f64>,
    },
    Hybrid {
        vector: Option<Vector>,
        min_similarity: Option<f64>,
        text_weight: f64,
        semantic_weight: f64,
    },
}
```

How a search ranks its matches.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Text"></a>

### Text

The documents whose text fields match the terms, most relevant first.

<a id="variant.Semantic"></a>

### Semantic

The documents closest to `vector`, the terms’ embedding, most similar first.

<a id="variant.Semantic.fields"></a>

#### Fields

<a id="variant.Semantic.field.vector"></a>

[§](#variant.Semantic.field.vector)`vector: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Vector</code>](../db/struct.Vector.md)`>`

The embedding of the terms, or `None` when the model declares no embeddings and the engine embeds the documents and the terms itself.

<a id="variant.Semantic.field.min_similarity"></a>

[§](#variant.Semantic.field.min_similarity)`min_similarity: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>f64</code>](https://doc.rust-lang.org/nightly/std/primitive.f64.html)`>`

The least cosine similarity of a match, from 0 to 1, or `None` for the engine’s own cutoff, if any.

<a id="variant.Hybrid"></a>

### Hybrid

The text matches and the semantic matches, merged by the engine with each ranking’s weight.

<a id="variant.Hybrid.fields"></a>

#### Fields

<a id="variant.Hybrid.field.vector"></a>

[§](#variant.Hybrid.field.vector)`vector: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Vector</code>](../db/struct.Vector.md)`>`

The embedding of the terms, or `None` when the engine embeds them itself.

<a id="variant.Hybrid.field.min_similarity"></a>

[§](#variant.Hybrid.field.min_similarity)`min_similarity: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>f64</code>](https://doc.rust-lang.org/nightly/std/primitive.f64.html)`>`

The least cosine similarity of a semantic match, from 0 to 1, or `None` for the engine’s own cutoff, if any.

<a id="variant.Hybrid.field.text_weight"></a>

[§](#variant.Hybrid.field.text_weight)`text_weight: `[<code>f64</code>](https://doc.rust-lang.org/nightly/std/primitive.f64.html)

How much the text ranking counts.

<a id="variant.Hybrid.field.semantic_weight"></a>

[§](#variant.Hybrid.field.semantic_weight)`semantic_weight: `[<code>f64</code>](https://doc.rust-lang.org/nightly/std/primitive.f64.html)

How much the semantic ranking counts.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Ranking"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

### `impl Clone for Ranking`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

#### `fn clone(&self) -> Ranking`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Ranking"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

### `impl Debug for Ranking`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Ranking"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

### `impl PartialEq for Ranking`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

#### `fn eq(&self, other: &Ranking) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Ranking"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/engine.rs#88)

### `impl StructuralPartialEq for Ranking`
