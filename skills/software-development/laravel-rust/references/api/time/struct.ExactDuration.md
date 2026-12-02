> Laravel Rust 0.1.4 · `laravel::time::ExactDuration` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ExactDuration.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#49)

[laravel](../index.md)::[time](index.md)

# Struct ExactDuration 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#49)

``` rust
pub struct ExactDuration(/* private fields */);
```

An exact length of time, such as a queued job’s delay, a process’s timeout, or a session’s lifetime in config.

Framework APIs report lengths of time as `ExactDuration`. It compares and orders with `std::time::Duration` values and with spans such as `5.minutes()`, whose calendar units count from `laravel::now()` in UTC. It dereferences to a `Duration` and converts from a `Duration` or a span. A negative span or `SignedDuration` converts to zero.

It adds and subtracts another `ExactDuration` or a `Duration`, and panics on overflow as a `Duration` does. It serializes as a `Duration` does. It displays in Jiff’s friendly format, such as `5m` or `1h 30m`, so you may log it with `%`.

``` rust
use std::time::Duration;

use laravel::time::{ExactDuration, ToSpan};

let timeout = ExactDuration::from(Duration::from_secs(300));

assert_eq!(timeout, 5.minutes());
assert!(timeout > 100.seconds());
assert_eq!(timeout.as_secs(), 300);
assert_eq!(Some(timeout), Some(5.minutes().into()));

let mut total = Duration::ZERO;
total += timeout;

assert_eq!(timeout + Duration::from_secs(60), 6.minutes());
assert_eq!([timeout, timeout].into_iter().sum::<ExactDuration>(), 10.minutes());

let json = serde_json::to_string(&timeout).unwrap();
assert_eq!(json, serde_json::to_string(&Duration::from_secs(300)).unwrap());
assert_eq!(serde_json::from_str::<ExactDuration>(&json).unwrap(), timeout);

assert_eq!(timeout.to_string(), "5m");
assert_eq!(ExactDuration::from(Duration::from_millis(5_400_250)).to_string(), "1h 30m 250ms");
```

<a id="deref-methods-Duration"></a>

## Methods from [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html)\<Target = [Duration](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html)\>

<a id="deref-methods-Duration-1"></a>

<a id="method.is_zero"></a>

1.53.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#568)

#### `pub fn is_zero(&self) -> bool`

Returns true if this `Duration` spans no time.

<a id="examples"></a>

##### [§](#examples)Examples

``` rust
use std::time::Duration;

assert!(Duration::ZERO.is_zero());
assert!(Duration::new(0, 0).is_zero());
assert!(Duration::from_nanos(0).is_zero());
assert!(Duration::from_secs(0).is_zero());

assert!(!Duration::new(1, 1).is_zero());
assert!(!Duration::from_nanos(1).is_zero());
assert!(!Duration::from_secs(1).is_zero());
```

<a id="method.as_secs"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#596)

#### `pub fn as_secs(&self) -> u64`

Returns the number of *whole* seconds contained by this `Duration`.

The returned value does not include the fractional (nanosecond) part of the duration, which can be obtained using [`subsec_nanos`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html#method.subsec_nanos "method core::time::Duration::subsec_nanos").

<a id="examples-1"></a>

##### [§](#examples-1)Examples

``` rust
use std::time::Duration;

let duration = Duration::new(5, 730_023_852);
assert_eq!(duration.as_secs(), 5);
```

To determine the total number of seconds represented by the `Duration` including the fractional part, use [`as_secs_f64`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html#method.as_secs_f64 "method core::time::Duration::as_secs_f64") or [`as_secs_f32`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html#method.as_secs_f32 "method core::time::Duration::as_secs_f32")

<a id="method.subsec_millis"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#619)

#### `pub fn subsec_millis(&self) -> u32`

Returns the fractional part of this `Duration`, in whole milliseconds.

This method does **not** return the length of the duration when represented by milliseconds. The returned number always represents a fractional portion of a second (i.e., it is less than one thousand).

<a id="examples-2"></a>

##### [§](#examples-2)Examples

``` rust
use std::time::Duration;

let duration = Duration::from_millis(5_432);
assert_eq!(duration.as_secs(), 5);
assert_eq!(duration.subsec_millis(), 432);
```

<a id="method.subsec_micros"></a>

1.27.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#642)

#### `pub fn subsec_micros(&self) -> u32`

Returns the fractional part of this `Duration`, in whole microseconds.

This method does **not** return the length of the duration when represented by microseconds. The returned number always represents a fractional portion of a second (i.e., it is less than one million).

<a id="examples-3"></a>

##### [§](#examples-3)Examples

``` rust
use std::time::Duration;

let duration = Duration::from_micros(1_234_567);
assert_eq!(duration.as_secs(), 1);
assert_eq!(duration.subsec_micros(), 234_567);
```

<a id="method.subsec_nanos"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#665)

#### `pub fn subsec_nanos(&self) -> u32`

Returns the fractional part of this `Duration`, in nanoseconds.

This method does **not** return the length of the duration when represented by nanoseconds. The returned number always represents a fractional portion of a second (i.e., it is less than one billion).

<a id="examples-4"></a>

##### [§](#examples-4)Examples

``` rust
use std::time::Duration;

let duration = Duration::from_millis(5_010);
assert_eq!(duration.as_secs(), 5);
assert_eq!(duration.subsec_nanos(), 10_000_000);
```

<a id="method.as_millis"></a>

1.33.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#683)

#### `pub fn as_millis(&self) -> u128`

Returns the total number of whole milliseconds contained by this `Duration`.

<a id="examples-5"></a>

##### [§](#examples-5)Examples

``` rust
use std::time::Duration;

let duration = Duration::new(5, 730_023_852);
assert_eq!(duration.as_millis(), 5_730);
```

<a id="method.as_micros"></a>

1.33.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#702)

#### `pub fn as_micros(&self) -> u128`

Returns the total number of whole microseconds contained by this `Duration`.

<a id="examples-6"></a>

##### [§](#examples-6)Examples

``` rust
use std::time::Duration;

let duration = Duration::new(5, 730_023_852);
assert_eq!(duration.as_micros(), 5_730_023);
```

<a id="method.as_nanos"></a>

1.33.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#721)

#### `pub fn as_nanos(&self) -> u128`

Returns the total number of nanoseconds contained by this `Duration`.

<a id="examples-7"></a>

##### [§](#examples-7)Examples

``` rust
use std::time::Duration;

let duration = Duration::new(5, 730_023_852);
assert_eq!(duration.as_nanos(), 5_730_023_852);
```

<a id="method.as_weeks"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#745)

#### `pub fn as_weeks(&self) -> u64`

🔬This is a nightly-only experimental API. (`duration_extractors`)

Returns the number of *whole* weeks contained by this `Duration`.

The returned value does not include any fractional component corresponding to units less than a week of the duration.

For this method, one week is defined as 7 days, or 604,800 seconds.

<a id="examples-8"></a>

##### [§](#examples-8)Examples

``` rust
#![feature(duration_extractors)]
#![feature(duration_constructors)]
use std::time::Duration;

let duration = Duration::from_days(40);
assert_eq!(duration.as_weeks(), 5);
```

<a id="method.as_days"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#768)

#### `pub fn as_days(&self) -> u64`

🔬This is a nightly-only experimental API. (`duration_extractors`)

Returns the number of *whole* days contained by this `Duration`.

The returned value does not include any fractional component corresponding to units less than a day of the duration.

For this method, one day is defined as 24 hours, or 86,400 seconds.

<a id="examples-9"></a>

##### [§](#examples-9)Examples

``` rust
#![feature(duration_extractors)]
use std::time::Duration;

let duration = Duration::from_hours(130);
assert_eq!(duration.as_days(), 5);
```

<a id="method.as_hours"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#791)

#### `pub fn as_hours(&self) -> u64`

🔬This is a nightly-only experimental API. (`duration_extractors_lite`)

Returns the number of *whole* hours contained by this `Duration`.

The returned value does not include any fractional component corresponding to units less than an hour of the duration.

For this method, one hour is defined as 60 minutes, or 3,600 seconds.

<a id="examples-10"></a>

##### [§](#examples-10)Examples

``` rust
#![feature(duration_extractors_lite)]
use std::time::Duration;

let duration = Duration::from_mins(320);
assert_eq!(duration.as_hours(), 5);
```

<a id="method.as_mins"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#814)

#### `pub fn as_mins(&self) -> u64`

🔬This is a nightly-only experimental API. (`duration_extractors_lite`)

Returns the number of *whole* minutes contained by this `Duration`.

The returned value does not include any fractional component corresponding to units less than a minute of the duration.

For this method, one minute is defined as 60 seconds.

<a id="examples-11"></a>

##### [§](#examples-11)Examples

``` rust
#![feature(duration_extractors_lite)]
use std::time::Duration;

let duration = Duration::from_secs(320);
assert_eq!(duration.as_mins(), 5);
```

<a id="method.as_secs_f64"></a>

1.38.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#1049)

#### `pub fn as_secs_f64(&self) -> f64`

Returns the number of seconds contained by this `Duration` as `f64`.

The returned value includes the fractional (nanosecond) part of the duration.

<a id="examples-12"></a>

##### [§](#examples-12)Examples

``` rust
use std::time::Duration;

let dur = Duration::new(2, 700_000_000);
assert_eq!(dur.as_secs_f64(), 2.7);
```

<a id="method.as_secs_f32"></a>

1.38.0 · [Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#1068)

#### `pub fn as_secs_f32(&self) -> f32`

Returns the number of seconds contained by this `Duration` as `f32`.

The returned value includes the fractional (nanosecond) part of the duration.

<a id="examples-13"></a>

##### [§](#examples-13)Examples

``` rust
use std::time::Duration;

let dur = Duration::new(2, 700_000_000);
assert_eq!(dur.as_secs_f32(), 2.7);
```

<a id="method.as_millis_f64"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#1087)

#### `pub fn as_millis_f64(&self) -> f64`

🔬This is a nightly-only experimental API. (`duration_millis_float`)

Returns the number of milliseconds contained by this `Duration` as `f64`.

The returned value includes the fractional (nanosecond) part of the duration.

<a id="examples-14"></a>

##### [§](#examples-14)Examples

``` rust
#![feature(duration_millis_float)]
use std::time::Duration;

let dur = Duration::new(2, 345_678_000);
assert_eq!(dur.as_millis_f64(), 2_345.678);
```

<a id="method.as_millis_f32"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#1107)

#### `pub fn as_millis_f32(&self) -> f32`

🔬This is a nightly-only experimental API. (`duration_millis_float`)

Returns the number of milliseconds contained by this `Duration` as `f32`.

The returned value includes the fractional (nanosecond) part of the duration.

<a id="examples-15"></a>

##### [§](#examples-15)Examples

``` rust
#![feature(duration_millis_float)]
use std::time::Duration;

let dur = Duration::new(2, 345_678_000);
assert_eq!(dur.as_millis_f32(), 2_345.678);
```

<a id="method.display_seconds"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/time.rs.html#1478)

#### `pub fn display_seconds(&self) -> DisplaySeconds`

🔬This is a nightly-only experimental API. (`duration_display_seconds`)

Displays `Duration` in seconds, even if it only contains the nanosecond part.

Unlike [`Duration::as_secs_f32`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html#method.as_secs_f32 "method core::time::Duration::as_secs_f32") or [`Duration::as_secs_f64`](https://doc.rust-lang.org/nightly/core/time/struct.Duration.html#method.as_secs_f64 "method core::time::Duration::as_secs_f64"), which convert to floating-point numbers and may lose precision, this method displays a precise value. If the formatting precision `{:.N}` is explicitly specified:

- `N` \< 9: it rounds the subsecond part with tie resolution to even.
- `N` = 9: it displays the precise 9-digit subsecond part.
- `N` \> 9: it appends trailing zeros to the subsecond part.

<a id="examples-16"></a>

##### [§](#examples-16)Examples

``` rust
#![feature(duration_display_seconds)]
use std::time::Duration;

// Display a duration longer than a second as seconds.
assert_eq!(Duration::new(2, 0).display_seconds().to_string(), "2s");
// Display a duration shorter than a second as seconds.
assert_eq!(Duration::new(0, 2).display_seconds().to_string(), "0.000000002s");

// `display_seconds` displays a precise value.
assert_eq!(
    format!("{}", Duration::new(1_000_000_000_000, 1).display_seconds()),
    "1000000000000.000000001s",
);
// If formatting precision (< 9) is explicitly specified, it rounds
// the subsecond part with tie resolution to even.
assert_eq!(
    format!("{:.0}", Duration::new(1_000_000_000_000, 1).display_seconds()),
    "1000000000000s",
);
// If formatting precision (> 9) is explicitly specified, it appends
// trailing zeros to the subsecond part.
assert_eq!(
    format!("{:.10}", Duration::new(1_000_000_000_000, 1).display_seconds()),
    "1000000000000.0000000010s",
);
// In contrast, `as_secs_f64` converts it to a floating-point number
// and may introduce floating-point computation errors.
assert_eq!(
    format!("{}", Duration::new(1_000_000_000_000, 1).as_secs_f64()),
    "1000000000000",
);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Add-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#137)

### `impl Add for ExactDuration`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#138)

#### `type Output = ExactDuration`

The resulting type after applying the `+` operator.

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#140)

#### `fn add(self, other: ExactDuration) -> ExactDuration`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-Add%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#145)

### `impl Add<Duration> for ExactDuration`

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#146)

#### `type Output = ExactDuration`

The resulting type after applying the `+` operator.

<a id="method.add-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#148)

#### `fn add(self, other: Duration) -> ExactDuration`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-AddAssign-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#185)

### `impl AddAssign for ExactDuration`

<a id="method.add_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#186)

#### `fn add_assign(&mut self, other: ExactDuration)`

Performs the `+=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.AddAssign.html#tymethod.add_assign)

<a id="impl-AddAssign%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#191)

### `impl AddAssign<Duration> for ExactDuration`

<a id="method.add_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#192)

#### `fn add_assign(&mut self, other: Duration)`

Performs the `+=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.AddAssign.html#tymethod.add_assign)

<a id="impl-Clone-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Clone for ExactDuration`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn clone(&self) -> ExactDuration`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Copy for ExactDuration`

<a id="impl-Debug-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#65)

### `impl Debug for ExactDuration`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#66)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Default for ExactDuration`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn default() -> ExactDuration`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#57)

### `impl Deref for ExactDuration`

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#58)

#### `type Target = Duration`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#60)

#### `fn deref(&self) -> &Duration`

Dereferences the value.

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [ExactDuration](struct.ExactDuration.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<ExactDuration, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#71)

### `impl Display for ExactDuration`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#72)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Eq for ExactDuration`

<a id="impl-From%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#77)

### `impl From<Duration> for ExactDuration`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#78)

#### `fn from(duration: Duration) -> ExactDuration`

Converts to this type from the input type.

<a id="impl-From%3CExactDuration%3E-for-ZonedDateTimeArithmetic"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#101)

### `impl From<ExactDuration> for ZonedDateTimeArithmetic`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#102)

#### `fn from(duration: ExactDuration) -> ZonedDateTimeArithmetic`

Converts to this type from the input type.

<a id="impl-From%3CExactDuration%3E-for-Moment"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#76)

### `impl From<ExactDuration> for Moment`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/moment.rs#77)

#### `fn from(duration: ExactDuration) -> Moment`

Converts to this type from the input type.

<a id="impl-From%3CSignedDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#89)

### `impl From<SignedDuration> for ExactDuration`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#90)

#### `fn from(duration: SignedDuration) -> ExactDuration`

Converts to this type from the input type.

<a id="impl-From%3CSpan%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#83)

### `impl From<Span> for ExactDuration`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#84)

#### `fn from(span: Span) -> ExactDuration`

Converts to this type from the input type.

<a id="impl-Hash-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Hash for ExactDuration`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-Ord-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Ord for ExactDuration`

<a id="method.cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn cmp(&self, other: &ExactDuration) -> Ordering`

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

<a id="impl-PartialEq-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl PartialEq for ExactDuration`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn eq(&self, other: &ExactDuration) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#107)

### `impl PartialEq<Duration> for ExactDuration`

<a id="method.eq-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#108)

#### `fn eq(&self, duration: &Duration) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3CSignedDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#119)

### `impl PartialEq<SignedDuration> for ExactDuration`

<a id="method.eq-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#120)

#### `fn eq(&self, duration: &SignedDuration) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3CSpan%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#113)

### `impl PartialEq<Span> for ExactDuration`

<a id="method.eq-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#114)

#### `fn eq(&self, span: &Span) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-3"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialOrd-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl PartialOrd for ExactDuration`

<a id="method.partial_cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn partial_cmp(&self, other: &ExactDuration) -> Option<Ordering>`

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

<a id="impl-PartialOrd%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#125)

### `impl PartialOrd<Duration> for ExactDuration`

<a id="method.partial_cmp-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#126)

#### `fn partial_cmp(&self, duration: &Duration) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-PartialOrd%3CSpan%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#131)

### `impl PartialOrd<Span> for ExactDuration`

<a id="method.partial_cmp-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#132)

#### `fn partial_cmp(&self, span: &Span) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-Project-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1291)

### `impl Project for ExactDuration`

<a id="method.project"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1292)

#### `fn project<'a>( &'a self, _: Option<&'a InputValue>, _: &str, _: &ProjectContext, ) -> Decoded<'a>`

<a id="associatedconstant.HAS_TRANSFORM"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1093)

#### `const HAS_TRANSFORM: bool = false`

<a id="method.transform"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1097)

#### `fn transform(&mut self)`

<a id="impl-Serialize-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl Serialize for ExactDuration`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#47)

### `impl StructuralPartialEq for ExactDuration`

<a id="impl-Sub-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#161)

### `impl Sub for ExactDuration`

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#162)

#### `type Output = ExactDuration`

The resulting type after applying the `-` operator.

<a id="method.sub"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#164)

#### `fn sub(self, other: ExactDuration) -> ExactDuration`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-Sub%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#169)

### `impl Sub<Duration> for ExactDuration`

<a id="associatedtype.Output-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#170)

#### `type Output = ExactDuration`

The resulting type after applying the `-` operator.

<a id="method.sub-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#172)

#### `fn sub(self, other: Duration) -> ExactDuration`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)

<a id="impl-SubAssign-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#203)

### `impl SubAssign for ExactDuration`

<a id="method.sub_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#204)

#### `fn sub_assign(&mut self, other: ExactDuration)`

Performs the `-=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.SubAssign.html#tymethod.sub_assign)

<a id="impl-SubAssign%3CDuration%3E-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#209)

### `impl SubAssign<Duration> for ExactDuration`

<a id="method.sub_assign-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#210)

#### `fn sub_assign(&mut self, other: Duration)`

Performs the `-=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.SubAssign.html#tymethod.sub_assign)

<a id="impl-Sum-for-ExactDuration"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#221)

### `impl Sum for ExactDuration`

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/exact.rs#222)

#### `fn sum<I>(durations: I) -> ExactDuration`

where I: [Iterator](https://doc.rust-lang.org/nightly/core/iter/traits/iterator/trait.Iterator.html)\<Item = [ExactDuration](struct.ExactDuration.md)\>,

Takes an iterator and generates `Self` from the elements by “summing up” the items.
