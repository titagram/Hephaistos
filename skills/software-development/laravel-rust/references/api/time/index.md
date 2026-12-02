> Laravel Rust 0.1.4 · `laravel::time` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/time/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/time.rs#1)

[laravel](../index.md)

# Module time 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/time.rs#1)

Dates and times.

Whether you’re showing when a post was published or checking whether an invitation has expired, you work with dates. This module re-exports [Jiff](https://docs.rs/jiff)’s types, traits, and modules, so applications use Laravel’s version without adding the dependency. [`laravel::now()`](../fn.now.md "fn laravel::now") returns the current time, [`Dates`](../prelude/trait.Dates.md "trait laravel::time::Dates") adds everyday checks, arithmetic, and formatting, and [`ExactDuration`](struct.ExactDuration.md "struct laravel::time::ExactDuration") and [`Moment`](struct.Moment.md "struct laravel::time::Moment") are the lengths and points in time that framework APIs take and report.

``` rust
use laravel::time::{Dates, ToSpan};

let expires_at = laravel::now().plus(7.days());

let shown = expires_at.format("%B %-d, %Y");

assert!(expires_at.is_future());
```

See [Dates and time](../../manual/time.md).

<a id="modules"></a>

## Modules

[civil](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/index.html)  
Facilities for dealing with inexact dates and times.

[fmt](https://docs.rs/laravel-rust/0.1.4/laravel/time/fmt/index.html)  
Configurable support for printing and parsing datetimes and durations.

[tz](https://docs.rs/laravel-rust/0.1.4/laravel/time/tz/index.html)  
Routines for interacting with time zones and the zoneinfo database.

<a id="structs"></a>

## Structs

[Error](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Error.html)  
An error that can occur in this crate.

[ExactDuration](struct.ExactDuration.md)  
An exact length of time, such as a queued job’s delay, a process’s timeout, or a session’s lifetime in config.

[Moment](struct.Moment.md)  
A point in time, given as a span from now or as the time itself, such as a queued job’s delay or a temporary URL’s expiration.

[SignedDuration](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SignedDuration.html)  
A signed duration of time represented as a 96-bit integer of nanoseconds.

[SignedDurationRound](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SignedDurationRound.html)  
Options for [`SignedDuration::round`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SignedDuration.html#method.round "method laravel::time::SignedDuration::round").

[Span](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html)  
A span of time represented via a mixture of calendar and clock units.

[SpanArithmetic](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanArithmetic.html)  
Options for [`Span::checked_add`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html#method.checked_add "method laravel::time::Span::checked_add") and [`Span::checked_sub`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html#method.checked_sub "method laravel::time::Span::checked_sub").

[SpanCompare](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanCompare.html)  
Options for [`Span::compare`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html#method.compare "method laravel::time::Span::compare").

[SpanFieldwise](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanFieldwise.html)  
A wrapper for [`Span`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html "struct laravel::time::Span") that implements the `Hash`, `Eq` and `PartialEq` traits.

[SpanRelativeTo](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanRelativeTo.html)  
A relative datetime for use with [`Span`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html "struct laravel::time::Span") APIs.

[SpanRound](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanRound.html)  
Options for [`Span::round`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html#method.round "method laravel::time::Span::round").

[SpanTotal](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.SpanTotal.html)  
Options for [`Span::total`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html#method.total "method laravel::time::Span::total").

[Timestamp](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)  
An instant in time represented as the number of nanoseconds since the Unix epoch.

[TimestampArithmetic](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.TimestampArithmetic.html)  
Options for [`Timestamp::checked_add`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.checked_add "method laravel::time::Timestamp::checked_add") and [`Timestamp::checked_sub`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.checked_sub "method laravel::time::Timestamp::checked_sub").

[TimestampDifference](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.TimestampDifference.html)  
Options for [`Timestamp::since`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.since "method laravel::time::Timestamp::since") and [`Timestamp::until`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.until "method laravel::time::Timestamp::until").

[TimestampDisplayWithOffset](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.TimestampDisplayWithOffset.html)  
A type for formatting a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp") with a specific offset.

[TimestampRound](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.TimestampRound.html)  
Options for [`Timestamp::round`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.round "method laravel::time::Timestamp::round").

[TimestampSeries](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.TimestampSeries.html)  
An iterator over periodic timestamps, created by [`Timestamp::series`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.series "method laravel::time::Timestamp::series").

[ZonedDateTime](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html)  
A time zone aware instant in time.

[ZonedDateTimeArithmetic](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeArithmetic.html)  
Options for [`Timestamp::checked_add`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.checked_add "method laravel::time::Timestamp::checked_add") and [`Timestamp::checked_sub`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html#method.checked_sub "method laravel::time::Timestamp::checked_sub").

[ZonedDateTimeDifference](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeDifference.html)  
Options for [`ZonedDateTime::since`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html#method.since "method laravel::time::ZonedDateTime::since") and [`ZonedDateTime::until`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html#method.until "method laravel::time::ZonedDateTime::until").

[ZonedDateTimeRound](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeRound.html)  
Options for [`ZonedDateTime::round`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html#method.round "method laravel::time::ZonedDateTime::round").

[ZonedDateTimeSeries](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeSeries.html)  
An iterator over periodic zoned datetimes, created by [`ZonedDateTime::series`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html#method.series "method laravel::time::ZonedDateTime::series").

[ZonedDateTimeWith](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTimeWith.html)  
A builder for setting the fields on a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime").

<a id="enums"></a>

## Enums

[RoundMode](https://docs.rs/laravel-rust/0.1.4/laravel/time/enum.RoundMode.html)  
The mode for dealing with the remainder when rounding datetimes or spans.

[Unit](https://docs.rs/laravel-rust/0.1.4/laravel/time/enum.Unit.html)  
A way to refer to a single calendar or clock unit.

[Weekday](https://docs.rs/laravel-rust/0.1.4/laravel/time/enum.Weekday.html)  
A representation for the day of the week.

<a id="traits"></a>

## Traits

[Dates](trait.Dates.md)  
Everyday date checks, arithmetic, differences, and formatting, as methods on [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"), [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"), and [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date").

[ToSpan](https://docs.rs/laravel-rust/0.1.4/laravel/time/trait.ToSpan.html)  
A trait for enabling concise literals for creating [`Span`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html "struct laravel::time::Span") values.

<a id="functions"></a>

## Functions

[today](fn.today.md)  
Returns today’s date in UTC, on the application’s clock.
