> Laravel Rust 0.1.4 · `laravel::time::Dates` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/time/trait.Dates.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#37)

[laravel](../index.md)::[time](index.md)

# Trait Dates 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#37)

``` rust
pub trait Dates: Sized {
    // Required methods
    fn is_past(&self) -> bool;
    fn is_future(&self) -> bool;
    fn is_today(&self) -> bool;
    fn is_tomorrow(&self) -> bool;
    fn is_yesterday(&self) -> bool;
    fn is_weekend(&self) -> bool;
    fn is_same_day(&self, other: &Self) -> bool;
    fn is_between(&self, start: &Self, end: &Self) -> bool;
    fn plus(&self, span: Span) -> Self;
    fn minus(&self, span: Span) -> Self;
    fn diff_in_days(&self, other: &Self) -> i64;
    fn diff_in_hours(&self, other: &Self) -> i64;
    fn diff_in_minutes(&self, other: &Self) -> i64;
    fn diff_in_seconds(&self, other: &Self) -> i64;
    fn for_humans(&self) -> String;
    fn compact_for_humans(&self) -> String;
    fn format(&self, format: &str) -> String;

    // Provided method
    fn is_weekday(&self) -> bool { ... }
}
```

Everyday date checks, arithmetic, differences, and formatting, as methods on [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"), [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"), and [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date").

Comparisons with the present use [`laravel::now()`](../fn.now.md "fn laravel::now"), so tests can move the clock.

``` rust
use laravel::time::{Dates, ToSpan};

let now = laravel::now().timestamp();
let expires_at = now.plus(7.days());

assert!(expires_at.is_future());
assert_eq!(now.diff_in_days(&expires_at), 7);
assert_eq!(now.minus(3.minutes()).for_humans(), "3 minutes ago");
assert_eq!(now.minus(4.minutes()).compact_for_humans(), "4m ago");
```

Calendar checks, such as [`is_today`](../prelude/trait.Dates.md#tymethod.is_today "method laravel::prelude::Dates::is_today"), use a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime")’s own timezone, and UTC for a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"). To check the day in a user’s timezone, convert the value first, as in `timestamp.in_tz("America/Chicago")?.is_today()`.

<a id="panics"></a>

## [§](#panics)Panics

The methods that compare with now, such as [`is_past`](../prelude/trait.Dates.md#tymethod.is_past "method laravel::prelude::Dates::is_past"), [`is_today`](../prelude/trait.Dates.md#tymethod.is_today "method laravel::prelude::Dates::is_today"), and [`for_humans`](../prelude/trait.Dates.md#tymethod.for_humans "method laravel::prelude::Dates::for_humans"), panic outside the application, as [`now`](../fn.now.md "fn laravel::now") does.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.is_past"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#40)

#### `fn is_past(&self) -> bool`

Returns whether the value is before now. A [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") is past once its day ends.

<a id="tymethod.is_future"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#45)

#### `fn is_future(&self) -> bool`

Returns whether the value is after now. A [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") is in the future until its day starts.

<a id="tymethod.is_today"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#49)

#### `fn is_today(&self) -> bool`

Returns whether the value falls on today’s date.

<a id="tymethod.is_tomorrow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#53)

#### `fn is_tomorrow(&self) -> bool`

Returns whether the value falls on tomorrow’s date.

<a id="tymethod.is_yesterday"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#57)

#### `fn is_yesterday(&self) -> bool`

Returns whether the value falls on yesterday’s date.

<a id="tymethod.is_weekend"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#61)

#### `fn is_weekend(&self) -> bool`

Returns whether the value falls on a Saturday or a Sunday.

<a id="tymethod.is_same_day"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#71)

#### `fn is_same_day(&self, other: &Self) -> bool`

Returns whether the value falls on the same date as `other`, in this value’s timezone.

<a id="tymethod.is_between"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#75)

#### `fn is_between(&self, start: &Self, end: &Self) -> bool`

Returns whether the value is between `start` and `end`, including both.

<a id="tymethod.plus"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#88)

#### `fn plus(&self, span: Span) -> Self`

Returns the value a span later, such as `plus(7.days())` or `plus(1.month().hours(2))`.

Calendar units follow the calendar, so a month after January 31 is the end of February, and adding a day keeps the time of day across a daylight saving change. A [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp") counts calendar units in UTC.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the result is outside the years -9999 to 9999. For dates from user input, use `checked_add`, which returns an error instead.

<a id="tymethod.minus"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#96)

#### `fn minus(&self, span: Span) -> Self`

Returns the value a span earlier, counting units as [`plus`](../prelude/trait.Dates.md#tymethod.plus "method laravel::prelude::Dates::plus") does.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the result is outside the years -9999 to 9999.

<a id="tymethod.diff_in_days"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#102)

#### `fn diff_in_days(&self, other: &Self) -> i64`

Returns the whole days from this value to `other`, negative when `other` is earlier.

Days follow the calendar, so a 23-hour day still counts as one.

<a id="tymethod.diff_in_hours"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#106)

#### `fn diff_in_hours(&self, other: &Self) -> i64`

Returns the whole hours from this value to `other`, negative when `other` is earlier.

<a id="tymethod.diff_in_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#110)

#### `fn diff_in_minutes(&self, other: &Self) -> i64`

Returns the whole minutes from this value to `other`, negative when `other` is earlier.

<a id="tymethod.diff_in_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#114)

#### `fn diff_in_seconds(&self, other: &Self) -> i64`

Returns the whole seconds from this value to `other`, negative when `other` is earlier.

<a id="tymethod.for_humans"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#122)

#### `fn for_humans(&self) -> String`

Returns how long ago the value was, or how long until it comes, in words, such as “3 minutes ago”, “in 2 hours”, or “just now”.

A [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") returns text such as “today”, “2 days ago”, or “in 1 week”. The `for_humans` template filter returns the same text.

<a id="tymethod.compact_for_humans"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#127)

#### `fn compact_for_humans(&self) -> String`

Returns [`for_humans`](../prelude/trait.Dates.md#tymethod.for_humans "method laravel::prelude::Dates::for_humans") with an abbreviated unit, such as “4m ago” or “in 2h”. Keeps “just now” and “today” unchanged.

<a id="tymethod.format"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#140)

#### `fn format(&self, format: &str) -> String`

Formats the value with strftime directives, so `format("%B %-d, %Y")` returns `October 5, 2026`.

[Jiff’s documentation](https://docs.rs/laravel-rust/0.1.4/laravel/time/fmt/strtime/index.html "mod laravel::time::fmt::strtime") lists the directives. A [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp") formats in UTC.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the format is invalid, or when it asks for something the value doesn’t have, such as a time of day from a date.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.is_weekday"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#65)

#### `fn is_weekday(&self) -> bool`

Returns whether the value falls on a day from Monday to Friday.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Dates-for-Date"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#327)

### `impl Dates for Date`

<a id="impl-Dates-for-Timestamp"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#247)

### `impl Dates for Timestamp`

<a id="impl-Dates-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/time/dates.rs#165)

### `impl Dates for ZonedDateTime`
