> Laravel Rust 0.1.4 · `laravel::validation::Number` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Number.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#24)

[laravel](../index.md)::[validation](index.md)

# Struct Number 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#24)

``` rust
pub struct Number { /* private fields */ }
```

A bound or divisor for the numeric rules, converted from a Rust integer or float.

An integer keeps its full precision, even `u64::MAX`. A float compares by the decimal text that its `Display` implementation writes, so `0.1` is exactly one tenth. A rule with a NaN or infinite bound fails validation instead of panicking.

``` rust
use laravel::validation::{Number, Rule, Rules};

let limit: Number = u64::MAX.into();
let rules = Rules::new().field("count", [Rule::max_value(limit)]);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#23)

### `impl Clone for Number`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#23)

#### `fn clone(&self) -> Number`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#23)

### `impl Debug for Number`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#23)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#29)

### `impl Display for Number`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#30)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-From%3Cf32%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<f32> for Number`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: f32) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cf64%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<f64> for Number`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: f64) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Ci8%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<i8> for Number`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: i8) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Ci16%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<i16> for Number`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: i16) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Ci32%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<i32> for Number`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: i32) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Ci64%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<i64> for Number`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: i64) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Ci128%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<i128> for Number`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: i128) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cisize%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<isize> for Number`

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: isize) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cu8%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<u8> for Number`

<a id="method.from-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: u8) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cu16%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<u16> for Number`

<a id="method.from-9"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: u16) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cu32%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<u32> for Number`

<a id="method.from-10"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: u32) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cu64%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<u64> for Number`

<a id="method.from-11"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: u64) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cu128%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<u128> for Number`

<a id="method.from-12"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: u128) -> Number`

Converts to this type from the input type.

<a id="impl-From%3Cusize%3E-for-Number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

### `impl From<usize> for Number`

<a id="method.from-13"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/numeric.rs#47)

#### `fn from(value: usize) -> Number`

Converts to this type from the input type.
