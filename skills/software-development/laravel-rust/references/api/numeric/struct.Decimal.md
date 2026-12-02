> Laravel Rust 0.1.4 · `laravel::numeric::Decimal` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/numeric/struct.Decimal.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#166)

[laravel](../index.md)::[numeric](index.md)

# Struct Decimal 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#166)

``` rust
pub struct Decimal(/* private fields */);
```

An exact arbitrary-precision decimal for money, rates, and other values where binary floats would round.

A `Decimal` deserializes from a decimal string or a JSON number, and serializes as a string so that clients keep its precision. Create one by parsing text rather than converting a float.

Laravel’s request decoding keeps the exact numeric text for ordinary `Decimal` fields. If you decode with Serde directly, or through `untagged` or `flatten`, which buffer the input, send decimals as strings so they never pass through a float.

``` rust
use laravel::numeric::Decimal;

let amount: Decimal = "19.99".parse()?;
let fee: Decimal = "0.01".parse()?;

assert_eq!((amount + fee).to_string(), "20.00");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#182)

### `impl Decimal`

<a id="method.round"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#185)

#### `pub fn round(&self, round_digits: i64) -> Decimal`

Returns a decimal rounded to `round_digits` fractional digits (half-even).

<a id="method.with_scale"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#191)

#### `pub fn with_scale(&self, new_scale: i64) -> Decimal`

Returns a decimal rescaled to `new_scale` fractional digits.

<a id="method.abs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#197)

#### `pub fn abs(&self) -> Decimal`

Returns the absolute value of this decimal.

<a id="method.normalized"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#203)

#### `pub fn normalized(&self) -> Decimal`

Returns this decimal with trailing fractional zeros removed.

<a id="method.is_zero"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#209)

#### `pub fn is_zero(&self) -> bool`

Returns whether this decimal equals zero.

<a id="method.is_integer"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#215)

#### `pub fn is_integer(&self) -> bool`

Returns whether this decimal has no non-zero fractional digits.

<a id="method.fractional_digit_count"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#221)

#### `pub fn fractional_digit_count(&self) -> i64`

Returns the number of fractional digits represented by this decimal’s scale.

<a id="method.to_i64"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#228)

#### `pub fn to_i64(&self) -> Option<i64>`

Converts this decimal to an `i64` by truncating any fractional part, returning `None` if it doesn’t fit.

<a id="method.to_f64"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#234)

#### `pub fn to_f64(&self) -> Option<f64>`

Converts this decimal to the nearest `f64`, returning `None` if it overflows.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Add-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl Add for Decimal`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `type Output = Decimal`

The resulting type after applying the `+` operator.

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add(self, rhs: Decimal) -> <Decimal as Add>::Output`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-Add%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl Add<&Decimal> for Decimal`

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `type Output = Decimal`

The resulting type after applying the `+` operator.

<a id="method.add-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add(self, rhs: &Decimal) -> <Decimal as Add<&Decimal>>::Output`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-Add%3C%26Decimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl Add<&Decimal> for &Decimal`

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `type Output = Decimal`

The resulting type after applying the `+` operator.

<a id="method.add-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add(self, rhs: &Decimal) -> <&Decimal as Add<&Decimal>>::Output`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-Add%3CDecimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl Add<Decimal> for &Decimal`

<a id="associatedtype.Output-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `type Output = Decimal`

The resulting type after applying the `+` operator.

<a id="method.add-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add(self, rhs: Decimal) -> <&Decimal as Add<Decimal>>::Output`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-AddAssign-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl AddAssign for Decimal`

<a id="method.add_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add_assign(&mut self, rhs: Decimal)`

Performs the `+=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.AddAssign.html#tymethod.add_assign)

<a id="impl-AddAssign%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

### `impl AddAssign<&Decimal> for Decimal`

<a id="method.add_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#445)

#### `fn add_assign(&mut self, rhs: &Decimal)`

Performs the `+=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.AddAssign.html#tymethod.add_assign)

<a id="impl-Clone-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl Clone for Decimal`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn clone(&self) -> Decimal`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl Debug for Decimal`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-DecimalInternals-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#168)

### `impl DecimalInternals for Decimal`

<a id="method.as_bigdecimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#169)

#### `fn as_bigdecimal(&self) -> &BigDecimal`

Returns the underlying `BigDecimal`.

<a id="method.from_bigdecimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#173)

#### `fn from_bigdecimal(value: BigDecimal) -> Decimal`

Wraps a `BigDecimal` from a database driver or internal generator.

<a id="method.into_bigdecimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#177)

#### `fn into_bigdecimal(self) -> BigDecimal`

Unwraps the underlying `BigDecimal`.

<a id="impl-Decode-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#655)

### `impl Decode for Decimal`

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#656)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Decimal, Error>`

Decode the column at the zero-based position `index`. [Read more](../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

<a id="impl-Default-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl Default for Decimal`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn default() -> Decimal`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#285)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Decimal](struct.Decimal.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#286)

#### `fn deserialize<D>( deserializer: D, ) -> Result<Decimal, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#262)

### `impl Display for Decimal`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#263)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Div-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl Div for Decimal`

<a id="associatedtype.Output-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `type Output = Decimal`

The resulting type after applying the `/` operator.

<a id="method.div"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div(self, rhs: Decimal) -> <Decimal as Div>::Output`

Performs the `/` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html#tymethod.div)

<a id="impl-Div%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl Div<&Decimal> for Decimal`

<a id="associatedtype.Output-5"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `type Output = Decimal`

The resulting type after applying the `/` operator.

<a id="method.div-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div(self, rhs: &Decimal) -> <Decimal as Div<&Decimal>>::Output`

Performs the `/` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html#tymethod.div)

<a id="impl-Div%3C%26Decimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl Div<&Decimal> for &Decimal`

<a id="associatedtype.Output-6"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `type Output = Decimal`

The resulting type after applying the `/` operator.

<a id="method.div-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div(self, rhs: &Decimal) -> <&Decimal as Div<&Decimal>>::Output`

Performs the `/` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html#tymethod.div)

<a id="impl-Div%3CDecimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl Div<Decimal> for &Decimal`

<a id="associatedtype.Output-7"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `type Output = Decimal`

The resulting type after applying the `/` operator.

<a id="method.div-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div(self, rhs: Decimal) -> <&Decimal as Div<Decimal>>::Output`

Performs the `/` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html#tymethod.div)

<a id="impl-DivAssign-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl DivAssign for Decimal`

<a id="method.div_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div_assign(&mut self, rhs: Decimal)`

Performs the `/=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.DivAssign.html#tymethod.div_assign)

<a id="impl-DivAssign%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

### `impl DivAssign<&Decimal> for Decimal`

<a id="method.div_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#448)

#### `fn div_assign(&mut self, rhs: &Decimal)`

Performs the `/=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.DivAssign.html#tymethod.div_assign)

<a id="impl-Eq-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl Eq for Decimal`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#369)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Decimal](struct.Decimal.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#370)

#### `fn from(value: &&'a Decimal) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#363)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Decimal](struct.Decimal.md)\> for [Value](../db/enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#364)

#### `fn from(value: &'a Decimal) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#357)

### `impl From<Decimal> for Value<'_>`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#358)

#### `fn from(value: Decimal) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-From%3Ci8%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<i8> for Decimal`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: i8) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Ci16%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<i16> for Decimal`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: i16) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Ci32%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<i32> for Decimal`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: i32) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Ci64%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<i64> for Decimal`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: i64) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Ci128%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<i128> for Decimal`

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: i128) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cisize%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#359)

### `impl From<isize> for Decimal`

<a id="method.from-8"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#360)

#### `fn from(value: isize) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cu8%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<u8> for Decimal`

<a id="method.from-9"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: u8) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cu16%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<u16> for Decimal`

<a id="method.from-10"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: u16) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cu32%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<u32> for Decimal`

<a id="method.from-11"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: u32) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cu64%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<u64> for Decimal`

<a id="method.from-12"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: u64) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cu128%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

### `impl From<u128> for Decimal`

<a id="method.from-13"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#357)

#### `fn from(value: u128) -> Decimal`

Converts to this type from the input type.

<a id="impl-From%3Cusize%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#365)

### `impl From<usize> for Decimal`

<a id="method.from-14"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#366)

#### `fn from(value: usize) -> Decimal`

Converts to this type from the input type.

<a id="impl-FromStr-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#268)

### `impl FromStr for Decimal`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#269)

#### `type Err = ParseDecimalError`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#271)

#### `fn from_str(text: &str) -> Result<Decimal, <Decimal as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-Hash-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#239)

### `impl Hash for Decimal`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#240)

#### `fn hash<H>(&self, state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-JsonElement-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#18)

### `impl JsonElement for Decimal`

<a id="impl-Mul-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl Mul for Decimal`

<a id="associatedtype.Output-8"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `type Output = Decimal`

The resulting type after applying the `*` operator.

<a id="method.mul"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul(self, rhs: Decimal) -> <Decimal as Mul>::Output`

Performs the `*` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html#tymethod.mul)

<a id="impl-Mul%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl Mul<&Decimal> for Decimal`

<a id="associatedtype.Output-9"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `type Output = Decimal`

The resulting type after applying the `*` operator.

<a id="method.mul-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul(self, rhs: &Decimal) -> <Decimal as Mul<&Decimal>>::Output`

Performs the `*` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html#tymethod.mul)

<a id="impl-Mul%3C%26Decimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl Mul<&Decimal> for &Decimal`

<a id="associatedtype.Output-10"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `type Output = Decimal`

The resulting type after applying the `*` operator.

<a id="method.mul-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul(self, rhs: &Decimal) -> <&Decimal as Mul<&Decimal>>::Output`

Performs the `*` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html#tymethod.mul)

<a id="impl-Mul%3CDecimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl Mul<Decimal> for &Decimal`

<a id="associatedtype.Output-11"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `type Output = Decimal`

The resulting type after applying the `*` operator.

<a id="method.mul-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul(self, rhs: Decimal) -> <&Decimal as Mul<Decimal>>::Output`

Performs the `*` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html#tymethod.mul)

<a id="impl-MulAssign-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl MulAssign for Decimal`

<a id="method.mul_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul_assign(&mut self, rhs: Decimal)`

Performs the `*=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.MulAssign.html#tymethod.mul_assign)

<a id="impl-MulAssign%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

### `impl MulAssign<&Decimal> for Decimal`

<a id="method.mul_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#447)

#### `fn mul_assign(&mut self, rhs: &Decimal)`

Performs the `*=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.MulAssign.html#tymethod.mul_assign)

<a id="impl-Neg-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#450)

### `impl Neg for Decimal`

<a id="associatedtype.Output-12"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#451)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.neg"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#453)

#### `fn neg(self) -> <Decimal as Neg>::Output`

Performs the unary `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Neg.html#tymethod.neg)

<a id="impl-Neg-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#458)

### `impl Neg for &Decimal`

<a id="associatedtype.Output-13"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#459)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.neg-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#461)

#### `fn neg(self) -> <&Decimal as Neg>::Output`

Performs the unary `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Neg.html#tymethod.neg)

<a id="impl-Nullable-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#351)

### `impl Nullable for Decimal`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#352)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-Numeric-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for Decimal`

<a id="associatedtype.Sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = Decimal`

The type of the sum: an `i64` for integers, an `f64` for floats, a `Decimal` for decimals, and the wrapped type’s sum for a newtype.

<a id="impl-Ord-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl Ord for Decimal`

<a id="method.cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn cmp(&self, other: &Decimal) -> Ordering`

This method returns an [`Ordering`](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html "enum core::cmp::Ordering") between `self` and `other`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#tymethod.cmp)

<a id="method.max"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1098-1100)

#### `fn max(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the maximum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.max)

<a id="method.min"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1137-1139)

#### `fn min(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the minimum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.min)

<a id="method.clamp"></a>

1.50.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1163-1165)

#### `fn clamp(self, min: Self, max: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Restrict a value to a certain interval. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp)

<a id="method.clamp_to"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1198-1201)

#### `fn clamp_to<R>(self, range: R) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), R: [ClampBounds](https://doc.rust-lang.org/nightly/core/cmp/clamp/trait.ClampBounds.html)\<Self\>,

🔬This is a nightly-only experimental API. (`clamp_to`)

Restrict a value to a certain range. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp_to)

<a id="impl-Ordered-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for Decimal`

<a id="associatedtype.Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = Decimal`

The column’s type, without its `Option`.

<a id="impl-PartialEq-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl PartialEq for Decimal`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn eq(&self, other: &Decimal) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialOrd-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl PartialOrd for Decimal`

<a id="method.partial_cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

#### `fn partial_cmp(&self, other: &Decimal) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-Project-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1195)

### `impl Project for Decimal`

<a id="method.project"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1196)

#### `fn project<'a>( &'a self, _: Option<&'a InputValue>, _: &str, _: &ProjectContext, ) -> Decoded<'a>`

<a id="associatedconstant.HAS_TRANSFORM"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1093)

#### `const HAS_TRANSFORM: bool = false`

<a id="method.transform"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1097)

#### `fn transform(&mut self)`

<a id="impl-Serialize-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#279)

### `impl Serialize for Decimal`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#280)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#165)

### `impl StructuralPartialEq for Decimal`

<a id="impl-Sub-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl Sub for Decimal`

<a id="associatedtype.Output-14"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.sub"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub(self, rhs: Decimal) -> <Decimal as Sub>::Output`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-Sub%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl Sub<&Decimal> for Decimal`

<a id="associatedtype.Output-15"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.sub-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub(self, rhs: &Decimal) -> <Decimal as Sub<&Decimal>>::Output`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-Sub%3C%26Decimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl Sub<&Decimal> for &Decimal`

<a id="associatedtype.Output-16"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.sub-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub(self, rhs: &Decimal) -> <&Decimal as Sub<&Decimal>>::Output`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-Sub%3CDecimal%3E-for-%26Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl Sub<Decimal> for &Decimal`

<a id="associatedtype.Output-17"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `type Output = Decimal`

The resulting type after applying the `-` operator.

<a id="method.sub-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub(self, rhs: Decimal) -> <&Decimal as Sub<Decimal>>::Output`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-SubAssign-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl SubAssign for Decimal`

<a id="method.sub_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub_assign(&mut self, rhs: Decimal)`

Performs the `-=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.SubAssign.html#tymethod.sub_assign)

<a id="impl-SubAssign%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

### `impl SubAssign<&Decimal> for Decimal`

<a id="method.sub_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#446)

#### `fn sub_assign(&mut self, rhs: &Decimal)`

Performs the `-=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.SubAssign.html#tymethod.sub_assign)

<a id="impl-Sum-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#466)

### `impl Sum for Decimal`

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#467)

#### `fn sum<I>(iter: I) -> Decimal`

where I: [Iterator](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html)\<Item = [Decimal](struct.Decimal.md)\>,

Takes an iterator and generates `Self` from the elements by “summing up” the items.

<a id="impl-Sum%3C%26Decimal%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#472)

### impl\<'a\> [Sum](https://doc.rust-lang.org/nightly/core/iter/traits/accum/trait.Sum.html)\<&'a [Decimal](struct.Decimal.md)\> for [Decimal](struct.Decimal.md)

<a id="method.sum-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#473)

#### `fn sum<I>(iter: I) -> Decimal`

where I: [Iterator](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html)\<Item = &'a [Decimal](struct.Decimal.md)\>,

Takes an iterator and generates `Self` from the elements by “summing up” the items.

<a id="impl-TryFrom%3Cf32%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#371)

### `impl TryFrom<f32> for Decimal`

<a id="associatedtype.Error"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#372)

#### `type Error = ParseDecimalError`

The type returned in the event of a conversion error.

<a id="method.try_from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#374)

#### `fn try_from(value: f32) -> Result<Decimal, <Decimal as TryFrom<f32>>::Error>`

Performs the conversion.

<a id="impl-TryFrom%3Cf64%3E-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#384)

### `impl TryFrom<f64> for Decimal`

<a id="associatedtype.Error-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#385)

#### `type Error = ParseDecimalError`

The type returned in the event of a conversion error.

<a id="method.try_from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/numeric.rs#387)

#### `fn try_from(value: f64) -> Result<Decimal, <Decimal as TryFrom<f64>>::Error>`

Performs the conversion.
