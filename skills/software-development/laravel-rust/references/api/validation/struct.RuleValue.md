> Laravel Rust 0.1.4 · `laravel::validation::RuleValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.RuleValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#49)

[laravel](../index.md)::[validation](index.md)

# Struct RuleValue 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#49)

``` rust
pub struct RuleValue(/* private fields */);
```

A value that conditional and membership rules compare with, such as the `"ship"` in `Rule::required_if("delivery", "ship")`. Booleans, numbers, strings, JSON values, lists, and `Option`s convert into it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#48)

### `impl Clone for RuleValue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#48)

#### `fn clone(&self) -> RuleValue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#48)

### `impl Debug for RuleValue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#48)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26T%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#76)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\> for [RuleValue](struct.RuleValue.md)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[RuleValue](struct.RuleValue.md)\>,

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#77)

#### `fn from(value: &T) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3C%26%5BT%5D%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#106)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\> for [RuleValue](struct.RuleValue.md)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[RuleValue](struct.RuleValue.md)\>,

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#107)

#### `fn from(values: &[T]) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#82)

### `impl From<&str> for RuleValue`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#83)

#### `fn from(value: &str) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3C()%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<()> for RuleValue`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: ()) -> RuleValue`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#88)

### `impl From<Cow<'_, str>> for RuleValue`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#89)

#### `fn from(value: Cow<'_, str>) -> RuleValue`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<Map<String, Value>> for RuleValue`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: Map<String, Value>) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3CNumber%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<Number> for RuleValue`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: Number) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3COption%3CT%3E%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#114)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [RuleValue](struct.RuleValue.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[RuleValue](struct.RuleValue.md)\>,

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#115)

#### `fn from(value: Option<T>) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<String> for RuleValue`

<a id="method.from-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: String) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3CValue%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<Value> for RuleValue`

<a id="method.from-9"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: Value) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3CVec%3CT%3E%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#94)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>\> for [RuleValue](struct.RuleValue.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[RuleValue](struct.RuleValue.md)\>,

<a id="method.from-10"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#95)

#### `fn from(values: Vec<T>) -> RuleValue`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#100)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\> for [RuleValue](struct.RuleValue.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[RuleValue](struct.RuleValue.md)\>,

<a id="method.from-11"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#101)

#### `fn from(values: [T; N]) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cbool%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<bool> for RuleValue`

<a id="method.from-12"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: bool) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cf32%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<f32> for RuleValue`

<a id="method.from-13"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: f32) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cf64%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<f64> for RuleValue`

<a id="method.from-14"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: f64) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Ci8%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<i8> for RuleValue`

<a id="method.from-15"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: i8) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Ci16%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<i16> for RuleValue`

<a id="method.from-16"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: i16) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Ci32%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<i32> for RuleValue`

<a id="method.from-17"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: i32) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Ci64%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<i64> for RuleValue`

<a id="method.from-18"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: i64) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Ci128%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<i128> for RuleValue`

<a id="method.from-19"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: i128) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cisize%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<isize> for RuleValue`

<a id="method.from-20"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: isize) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cu8%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<u8> for RuleValue`

<a id="method.from-21"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: u8) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cu16%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<u16> for RuleValue`

<a id="method.from-22"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: u16) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cu32%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<u32> for RuleValue`

<a id="method.from-23"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: u32) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cu64%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<u64> for RuleValue`

<a id="method.from-24"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: u64) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cu128%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<u128> for RuleValue`

<a id="method.from-25"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: u128) -> RuleValue`

Converts to this type from the input type.

<a id="impl-From%3Cusize%3E-for-RuleValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

### `impl From<usize> for RuleValue`

<a id="method.from-26"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#71)

#### `fn from(value: usize) -> RuleValue`

Converts to this type from the input type.
