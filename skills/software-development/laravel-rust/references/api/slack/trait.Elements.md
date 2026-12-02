> Laravel Rust 0.1.4 · `laravel::slack::Elements` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/trait.Elements.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#307)

[laravel](../index.md)::[slack](index.md)

# Trait Elements 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#307)

``` rust
pub trait Elements<T> {
    // Required method
    fn into_elements(self) -> Vec<T>;
}
```

The elements of a block.

Pass an array or `Vec` of one kind of element, as in `[Button::link(..), Button::link(..)]`. To mix kinds, pass a tuple, as in `(Button::link(..), Select::new(..))`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_elements"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#309)

#### `fn into_elements(self) -> Vec<T>`

The elements, in order.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#343)

### impl\<T, A, B, C, D, E, F, G, H\> [Elements](trait.Elements.md)\<T\> for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, H: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#343)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#342)

### impl\<T, A, B, C, D, E, F, G\> [Elements](trait.Elements.md)\<T\> for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, G: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#342)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#341)

### impl\<T, A, B, C, D, E, F\> [Elements](trait.Elements.md)\<T\> for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, F: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#341)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#340)

### impl\<T, A, B, C, D, E\> [Elements](trait.Elements.md)\<T\> for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-3"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#340)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#339)

### impl\<T, A, B, C, D\> [Elements](trait.Elements.md)\<T\> for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-4"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#339)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#338)

### impl\<T, A, B, C\> [Elements](trait.Elements.md)\<T\> for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, C: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-5"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#338)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#337)

### impl\<T, A, B\> [Elements](trait.Elements.md)\<T\> for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>, B: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-6"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#337)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#336)

### impl\<T, A\> [Elements](trait.Elements.md)\<T\> for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-7"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#336)

#### `fn into_elements(self) -> Vec<T>`

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#312)

### impl\<T, E, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Elements](trait.Elements.md)\<T\> for [[E; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-8"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#313)

#### `fn into_elements(self) -> Vec<T>`

<a id="impl-Elements%3CT%3E-for-Vec%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#318)

### impl\<T, E\> [Elements](trait.Elements.md)\<T\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<E\>

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<T\>,

<a id="method.into_elements-9"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/blocks.rs#319)

#### `fn into_elements(self) -> Vec<T>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
