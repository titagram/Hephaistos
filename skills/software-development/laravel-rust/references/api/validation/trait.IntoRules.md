> Laravel Rust 0.1.4 · `laravel::validation::IntoRules` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.IntoRules.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1054)

[laravel](../index.md)::[validation](index.md)

# Trait IntoRules 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1054)

``` rust
pub trait IntoRules<M> {
    // Required method
    fn into_rules(self) -> impl Iterator<Item = Rule>;
}
```

The rules for one field, in a form that [`Rules::field`](struct.Rules.md#method.field "method laravel::validation::Rules::field") and [`Rules::each_value`](struct.Rules.md#method.each_value "method laravel::validation::Rules::each_value") accept.

Pass an array, `Vec`, or iterator of [`Rule`](struct.Rule.md "struct laravel::validation::Rule")s, or a tuple that mixes `Rule`s with rule objects such as `Unique` and `Exists`. The `M` parameter tells the two forms apart. Rust infers it, so you never name it.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1056)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

The rules, in order.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1094)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G, H, I, J, K, L)\> for [(A, B, C, D, E, F, G, H, I, J, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, L: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1094)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1093)

### impl\<A, B, C, D, E, F, G, H, I, J, K\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G, H, I, J, K)\> for [(A, B, C, D, E, F, G, H, I, J, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1093)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1092)

### impl\<A, B, C, D, E, F, G, H, I, J\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G, H, I, J)\> for [(A, B, C, D, E, F, G, H, I, J)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, J: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1092)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1091)

### impl\<A, B, C, D, E, F, G, H, I\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G, H, I)\> for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, I: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1091)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1090)

### impl\<A, B, C, D, E, F, G, H\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G, H)\> for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1090)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1089)

### impl\<A, B, C, D, E, F, G\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F, G)\> for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1089)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1088)

### impl\<A, B, C, D, E, F\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E, F)\> for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1088)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1087)

### impl\<A, B, C, D, E\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D, E)\> for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1087)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1086)

### impl\<A, B, C, D\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C, D)\> for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1086)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1085)

### impl\<A, B, C\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B, C)\> for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-9"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1085)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1084)

### impl\<A, B\> [IntoRules](trait.IntoRules.md)\<(Tuple, A, B)\> for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,

<a id="method.into_rules-10"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1084)

#### `fn into_rules(self) -> impl Iterator<Item = Rule>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1066)

### impl\<I, R\> [IntoRules](trait.IntoRules.md)\<(List, R)\> for I

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = R\>, R: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Rule](struct.Rule.md)\>,
