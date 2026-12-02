> Laravel Rust 0.1.4 · `laravel::db::IntoSelections` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoSelections.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1821)

[laravel](../index.md)::[db](index.md)

# Trait IntoSelections 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1821)

``` rust
pub trait IntoSelections {
    // Required method
    fn into_selections(self) -> Vec<Selection>;
}
```

A type that a query accepts as a select list. It may be an array or `Vec` of one item type, or a tuple that mixes item types.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_selections"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1823)

#### `fn into_selections(self) -> Vec<Selection>`

Convert the value into select list items.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1847)

### impl\<'a, T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoSelections](trait.IntoSelections.md) for &'a [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1851)

#### `fn into_selections(self) -> Vec<Selection>`

<a id="impl-IntoSelections-for-%26Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1856)

### impl\<'a, T\> [IntoSelections](trait.IntoSelections.md) for &'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1860)

#### `fn into_selections(self) -> Vec<Selection>`

<a id="impl-IntoSelections-for-%26%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1838)

### impl\<'a, T\> [IntoSelections](trait.IntoSelections.md) for &'a [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1842)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G, H, I, J, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, L: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G, H, I, J, K\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G, H, I, J, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G, H, I, J\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G, H, I, J)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G, H, I\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G, H\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F, G\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E, F\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D, E\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C, D\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B, C\> [IntoSelections](trait.IntoSelections.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A, B\> [IntoSelections](trait.IntoSelections.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

### impl\<A\> [IntoSelections](trait.IntoSelections.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1877)

#### `fn into_selections(self) -> Vec<Selection>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1826)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoSelections](trait.IntoSelections.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1827)

#### `fn into_selections(self) -> Vec<Selection>`

<a id="impl-IntoSelections-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1832)

### impl\<T\> [IntoSelections](trait.IntoSelections.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.into_selections-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1833)

#### `fn into_selections(self) -> Vec<Selection>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
