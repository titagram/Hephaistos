> Laravel Rust 0.1.4 · `laravel::validation::Rule` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Rule.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#40)

[laravel](../index.md)::[validation](index.md)

# Struct Rule 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#40)

``` rust
pub struct Rule { /* private fields */ }
```

A built-in or custom input validation rule.

Build rules with the constructors, such as [`Rule::required`](#method.required "associated function laravel::validation::Rule::required") and [`Rule::max_length`](#method.max_length "associated function laravel::validation::Rule::max_length").

Each `#[validate(..)]` attribute has a constructor of the same name. Where an attribute takes a list of values, the constructor takes an array. These constructors differ from their attributes:

- `decimal(2, 4)` is [`Rule::decimal_between`](#method.decimal_between "associated function laravel::validation::Rule::decimal_between").
- A bare `url` is `Rule::url(["http", "https"])`, and a bare `uuid` is `Rule::uuid(None)`.
- [`Rule::regex`](#method.regex "associated function laravel::validation::Rule::regex"), [`Rule::not_regex`](#method.not_regex "associated function laravel::validation::Rule::not_regex"), and [`Rule::date_format`](#method.date_format "associated function laravel::validation::Rule::date_format") return a `Result`, because a pattern can be invalid. The attributes check their patterns at compile time.
- With a table name, `exists("categories", "id")` is `Rule::exists_in::<i64>("categories", "id")`, which names the field’s type, and `unique("posts", "slug")` is `Rule::unique_in::<String>("posts", "slug")`.

``` rust
use laravel::validation::{Rule, Rules};

let rules = Rules::new()
    .field("username", [Rule::required(), Rule::ascii(), Rule::alpha_dash(), Rule::min_length(3)])
    .field("terms", [Rule::accepted()])
    .nullable("address")
    .field("address", [Rule::required_unless("delivery", "pickup")])
    .field("delivery", [Rule::one_of(["ship", "pickup"])]);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#247)

### `impl Rule`

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#277)

#### `pub fn message(self, message: impl Into<String>) -> Rule`

Replaces the message this rule reports when it fails.

The message may use the rule’s placeholders, such as `:attribute`, `:min`, `:max`, `:other`, `:value`, `:index`, and `:position`. For a custom rule, the replacement applies when the rule rejects input with [`Field::reject`](struct.Field.md#method.reject "method laravel::validation::Field::reject").

``` rust
use laravel::validation::{Rule, Rules, ValidationError};
use serde_json::json;

let rules = Rules::new()
    .field("email", [Rule::required().message("Please enter your :attribute.")])
    .label("email", "email address");

let input = serde_json::from_value(json!({}))?;
let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert_eq!(errors.errors()["email"], ["Please enter your email address."]);
```

<a id="method.bail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#285)

#### `pub const fn bail() -> Rule`

Stops validating this field and its children after the field’s first failed rule. The rule takes effect wherever it appears in the field’s rule list.

<a id="method.string"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#291)

#### `pub const fn string() -> Rule`

Requires a string without converting numbers or booleans to text.

<a id="method.min_length"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#297)

#### `pub const fn min_length(min: usize) -> Rule`

Requires at least this many Unicode scalar values in a string.

<a id="method.max_length"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#303)

#### `pub const fn max_length(max: usize) -> Rule`

Allows at most this many Unicode scalar values in a string.

<a id="method.one_of"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#308)

#### `pub fn one_of(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires a scalar whose text representation is one of these choices.

<a id="method.not_one_of"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#313)

#### `pub fn not_one_of(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Rejects scalars whose text representation is one of these choices.

<a id="method.confirmed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#321)

#### `pub const fn confirmed() -> Rule`

Requires the same value in `<name>_confirmation`, such as `password_confirmation` for `password`. The confirmation decodes as the field’s type, and the values compare as for [`Rule::same`](#method.same "associated function laravel::validation::Rule::same").

<a id="method.same"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#331)

#### `pub fn same(field: impl Into<String>) -> Rule`

Requires the same value as another field. A missing field counts as null.

Typed fields compare their decoded values, so `1` and `"1"` match on two `u32` fields. Untyped JSON values keep their types, so they differ on two `serde_json::Value` fields. A field of your own type needs `PartialEq`, `Eq`, and `Hash`; without them, validation fails with an error that names the type.

<a id="method.different"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#337)

#### `pub fn different(field: impl Into<String>) -> Rule`

Requires a different value from another field, compared as for [`Rule::same`](#method.same "associated function laravel::validation::Rule::same"). The rule passes when the other field is missing.

<a id="method.alpha"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#343)

#### `pub const fn alpha() -> Rule`

Requires a string containing only Unicode letters and combining marks.

<a id="method.alpha_num"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#349)

#### `pub const fn alpha_num() -> Rule`

Requires a string or number made of Unicode letters, marks, or numbers.

<a id="method.alpha_dash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#355)

#### `pub const fn alpha_dash() -> Rule`

Requires a string or number made of Unicode letters, marks, numbers, dashes, or underscores.

<a id="method.ascii"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#361)

#### `pub const fn ascii() -> Rule`

Requires a string containing only ASCII characters, including control characters.

<a id="method.lowercase"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#367)

#### `pub const fn lowercase() -> Rule`

Requires a string that Unicode lowercasing leaves unchanged.

<a id="method.uppercase"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#373)

#### `pub const fn uppercase() -> Rule`

Requires a string that Unicode uppercasing leaves unchanged.

<a id="method.starts_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#378)

#### `pub fn starts_with(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires a string that starts with one of these prefixes.

<a id="method.ends_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#383)

#### `pub fn ends_with(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires a string that ends with one of these suffixes.

<a id="method.doesnt_start_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#388)

#### `pub fn doesnt_start_with( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Rejects a string that starts with one of these prefixes.

<a id="method.doesnt_end_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#393)

#### `pub fn doesnt_end_with( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Rejects a string that ends with one of these suffixes.

<a id="method.digits"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#404)

#### `pub const fn digits(count: usize) -> Rule`

Requires exactly this many ASCII digits.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("pin", [Rule::digits(4)]);
```

<a id="method.digits_between"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#411)

#### `pub const fn digits_between(min: usize, max: usize) -> Rule`

Requires a number of ASCII digits from `min` through `max`. A reversed range fails validation.

<a id="method.min_digits"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#417)

#### `pub const fn min_digits(min: usize) -> Rule`

Requires at least this many ASCII digits.

<a id="method.max_digits"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#423)

#### `pub const fn max_digits(max: usize) -> Rule`

Allows at most this many ASCII digits.

<a id="method.min_value"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#434)

#### `pub fn min_value(min: impl Into<Number>) -> Rule`

Requires a number greater than or equal to `min`. The value may be a JSON number or a numeric string. Any other value fails with the `numeric` message.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("quantity", [Rule::min_value(1)]);
```

<a id="method.max_value"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#445)

#### `pub fn max_value(max: impl Into<Number>) -> Rule`

Requires a number less than or equal to `max`. The value may be a JSON number or a numeric string. Any other value fails with the `numeric` message.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("count", [Rule::max_value(u64::MAX)]);
```

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#458)

#### `pub fn between(min: impl Into<Number>, max: impl Into<Number>) -> Rule`

Requires a number from `min` through `max`.

The value may be a JSON number or a numeric string, as for [`Rule::min_value`](#method.min_value "associated function laravel::validation::Rule::min_value"). A reversed interval or a NaN or infinite bound fails validation instead of panicking.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("rating", [Rule::between(0.0, 5.0)]);
```

<a id="method.gt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#475)

#### `pub fn gt(field: impl Into<String>) -> Rule`

Requires a number greater than another submitted field.

The other field’s name resolves relative to the current object. The comparison fails when the other field is missing, null, or not numeric. A value that isn’t numeric fails with the `numeric` message. Both values compare by their submitted decimal digits, without rounding.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("maximum", [Rule::gt("minimum")]);
```

<a id="method.gte"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#487)

#### `pub fn gte(field: impl Into<String>) -> Rule`

Requires a number greater than or equal to another submitted field.

The other field resolves and compares as for [`Rule::gt`](#method.gt "associated function laravel::validation::Rule::gt").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("maximum", [Rule::gte("minimum")]);
```

<a id="method.lt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#499)

#### `pub fn lt(field: impl Into<String>) -> Rule`

Requires a number less than another submitted field.

The other field resolves and compares as for [`Rule::gt`](#method.gt "associated function laravel::validation::Rule::gt").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("discount", [Rule::lt("price")]);
```

<a id="method.lte"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#511)

#### `pub fn lte(field: impl Into<String>) -> Rule`

Requires a number less than or equal to another submitted field.

The other field resolves and compares as for [`Rule::gt`](#method.gt "associated function laravel::validation::Rule::gt").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("discount", [Rule::lte("price")]);
```

<a id="method.decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#533)

#### `pub const fn decimal(places: usize) -> Rule`

Requires exactly this many written decimal places in a numeric value.

A numeric string keeps its trailing zeros, so `"1.50"` has two places. A leading sign is allowed, and scientific notation fails. A JSON number counts the places of its decoded value. The rule doesn’t change the input.

``` rust
use laravel::validation::{Rule, Rules, Validate};

#[derive(serde::Deserialize, Validate)]
struct Product {
    #[validate(required, decimal(2))]
    price: String,
}

let rules = Rules::new().field("price", [Rule::decimal(2)]);
```

<a id="method.decimal_between"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#547)

#### `pub const fn decimal_between(min: usize, max: usize) -> Rule`

Requires a number of written decimal places from `min` through `max`. A reversed range fails validation.

The rule counts places as [`Rule::decimal`](#method.decimal "associated function laravel::validation::Rule::decimal") does.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("measurement", [Rule::decimal_between(2, 4)]);
```

<a id="method.multiple_of"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#569)

#### `pub fn multiple_of(divisor: impl Into<Number>) -> Rule`

Requires an exact multiple of `divisor`. The rule compares decimal digits, so it doesn’t suffer floating-point rounding: `"0.30"` is a multiple of `0.01`.

A divisor may be negative. A zero, NaN, or infinite divisor fails validation instead of panicking. An input of zero is a multiple of every finite, nonzero divisor.

``` rust
use laravel::validation::{Rule, Rules};
use serde_json::json;

let rules = Rules::new().field("price", [Rule::multiple_of(0.01)]);
let input = serde_json::from_value(json!({ "price": "0.30" }))?;

assert!(rules.validate(&input).await.is_ok());
```

<a id="method.date"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#590)

#### `pub const fn date() -> Rule`

Requires a real calendar date in `YYYY-MM-DD`, with a year from 0001 through 9999.

The rule checks the submitted text, which serde can then decode into a [`civil::Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date").

``` rust
use laravel::validation::{Rule, Rules, Validate};

#[derive(serde::Deserialize, Validate)]
struct Booking {
    #[validate(required, date)]
    starts_on: laravel::time::civil::Date,
}

let rules = Rules::new().field("starts_on", [Rule::required(), Rule::date()]);
```

<a id="method.datetime"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#612)

#### `pub const fn datetime() -> Rule`

Requires an RFC 3339 timestamp with seconds and an explicit UTC offset.

The rule accepts four-digit years and up to nine digits of fractional seconds, within the range of a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"). It rejects leap seconds. Serde can decode the text into a `Timestamp`.

``` rust
use laravel::validation::{Rule, Rules, Validate};

#[derive(serde::Deserialize, Validate)]
struct Appointment {
    #[validate(required, datetime)]
    starts_at: laravel::time::Timestamp,
}

let rules = Rules::new().field("starts_at", [Rule::required(), Rule::datetime()]);
```

<a id="method.date_format"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#635)

#### `pub fn date_format( formats: impl IntoIterator<Item = impl Into<String>>, ) -> Result<Rule, Error>`

Requires submitted text that matches one of these `strftime` formats exactly, such as `%d/%m/%Y`.

Each format must describe a complete calendar date, or a time of day that includes the hour. The rule checks that the date and time are real, then checks that formatting them again reproduces the submitted text. These formats don’t change how serde decodes the field, so decode it as a `String` and parse it in the handler.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the list is empty, or when a format has an invalid directive, describes an incomplete date, or can’t be parsed, such as one with a timezone abbreviation (`%Z`).

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("birthday", [Rule::date_format(["%d/%m/%Y", "%Y-%m-%d"])?]);
```

<a id="method.timezone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#658)

#### `pub const fn timezone() -> Rule`

Requires an IANA timezone name, such as `America/Chicago`. The rule looks the name up in the system’s timezone database, or in a bundled copy when the system has none. It accepts aliases and `UTC`, and rejects numeric offsets and POSIX timezone expressions.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("timezone", [Rule::required(), Rule::timezone()]);
```

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#675)

#### `pub fn after(field: impl Into<String>) -> Rule`

Requires a date or timestamp after another submitted field of the same kind.

Both values must be calendar dates that [`Rule::date`](#method.date "associated function laravel::validation::Rule::date") accepts, or timestamps that [`Rule::datetime`](#method.datetime "associated function laravel::validation::Rule::datetime") accepts. Timestamps compare as instants, to the nanosecond. Comparing a calendar date with a timestamp fails. A value that’s neither fails with the `date` message.

The argument always names a field, never a literal date, and resolves relative to the current object. The comparison fails when the other field is missing, null, or malformed.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("ends_on", [Rule::after("starts_on")]);
```

<a id="method.after_or_equal"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#687)

#### `pub fn after_or_equal(field: impl Into<String>) -> Rule`

Requires a date or timestamp on or after another submitted field of the same kind.

The values parse and the other field resolves as for [`Rule::after`](#method.after "associated function laravel::validation::Rule::after").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("ends_on", [Rule::after_or_equal("starts_on")]);
```

<a id="method.after_today"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#701)

#### `pub const fn after_today() -> Rule`

Requires a date after today. Today is the current date in UTC, as [`laravel::time::today`](../time/fn.today.md "fn laravel::time::today") returns it. A timestamp that [`Rule::datetime`](#method.datetime "associated function laravel::validation::Rule::datetime") accepts compares by its date in UTC. A value that’s neither a date nor a timestamp fails with the `date` message.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("starts_on", [Rule::after_today()]);
```

<a id="method.today_or_after"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#712)

#### `pub const fn today_or_after() -> Rule`

Requires today’s date or a later one, compared as [`Rule::after_today`](#method.after_today "associated function laravel::validation::Rule::after_today") compares.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("starts_on", [Rule::today_or_after()]);
```

<a id="method.before_today"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#723)

#### `pub const fn before_today() -> Rule`

Requires a date before today, compared as [`Rule::after_today`](#method.after_today "associated function laravel::validation::Rule::after_today") compares.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("born_on", [Rule::before_today()]);
```

<a id="method.today_or_before"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#734)

#### `pub const fn today_or_before() -> Rule`

Requires today’s date or an earlier one, compared as [`Rule::after_today`](#method.after_today "associated function laravel::validation::Rule::after_today") compares.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("paid_on", [Rule::today_or_before()]);
```

<a id="method.before"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#746)

#### `pub fn before(field: impl Into<String>) -> Rule`

Requires a date or timestamp before another submitted field of the same kind.

The values parse and the other field resolves as for [`Rule::after`](#method.after "associated function laravel::validation::Rule::after").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("starts_on", [Rule::before("ends_on")]);
```

<a id="method.before_or_equal"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#758)

#### `pub fn before_or_equal(field: impl Into<String>) -> Rule`

Requires a date or timestamp on or before another submitted field of the same kind.

The values parse and the other field resolves as for [`Rule::after`](#method.after "associated function laravel::validation::Rule::after").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("starts_on", [Rule::before_or_equal("ends_on")]);
```

<a id="method.date_equals"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#771)

#### `pub fn date_equals(field: impl Into<String>) -> Rule`

Requires a date or timestamp equal to another submitted field of the same kind.

The other field resolves as for [`Rule::after`](#method.after "associated function laravel::validation::Rule::after"). The comparison fails when the other field is missing or malformed, or when one value is a date and the other a timestamp.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("confirmed_at", [Rule::date_equals("starts_at")]);
```

<a id="method.email"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#786)

#### `pub const fn email() -> Rule`

Requires a single email address, including international local parts and domains.

The rule rejects display names, comments, domain literals, and control characters. The local part may be up to 64 UTF-8 bytes. The full address may be up to 254 bytes after the rule converts its domain to ASCII for checking. The rule doesn’t change the input.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("email", [Rule::required(), Rule::email()]);
```

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#801)

#### `pub fn url(schemes: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires an absolute URL with a host and one of these schemes.

Schemes compare without regard to case. An empty list accepts no URLs. The rule doesn’t change the submitted string or repair malformed syntax.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new()
    .field("website", [Rule::url(["http", "https"])])
    .field("callback", [Rule::url(["https"])]);
```

<a id="method.uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#823)

#### `pub fn uuid(version: impl Into<Option<u8>>) -> Rule`

Requires a UUID in canonical form, of this version. Pass a version from 1 through 8, or 0 for the nil UUID. `None` accepts any version, including the nil and max UUIDs. Any other version number fails validation instead of panicking.

``` rust
use laravel::validation::{Rule, Rules, Validate};

#[derive(serde::Deserialize, Validate)]
struct Account {
    #[validate(required, uuid(7))]
    id: uuid::Uuid,
}

let rules = Rules::new()
    .field("id", [Rule::required(), Rule::uuid(7)])
    .field("parent_id", [Rule::uuid(None)]);
```

<a id="method.ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#829)

#### `pub const fn ulid() -> Rule`

Requires a ULID in canonical form, in either case.

<a id="method.ip"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#835)

#### `pub const fn ip() -> Rule`

Requires an IPv4 or IPv6 address.

<a id="method.ipv4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#841)

#### `pub const fn ipv4() -> Rule`

Requires an IPv4 address.

<a id="method.ipv6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#847)

#### `pub const fn ipv6() -> Rule`

Requires an IPv6 address.

<a id="method.mac_address"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#853)

#### `pub const fn mac_address() -> Rule`

Requires a MAC address whose groups are separated by colons, hyphens, or dots.

<a id="method.hex_color"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#859)

#### `pub const fn hex_color() -> Rule`

Requires a `#` followed by 3, 4, 6, or 8 hexadecimal digits.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#865)

#### `pub const fn json() -> Rule`

Requires a string that holds valid JSON, including a scalar such as `null` or `12`.

<a id="method.base64"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#871)

#### `pub const fn base64() -> Rule`

Requires a string in canonical padded Base64 encoding.

<a id="method.regex"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#900)

#### `pub fn regex(pattern: impl AsRef<str>) -> Result<Rule, Error>`

Compiles a [regex](https://docs.rs/regex) that a submitted string or number must match.

The pattern may match anywhere in the text, so use anchors such as `\A` and `\z` to match the whole value. To reuse the compiled pattern, keep the rule or clone it.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the regex compilation error when the pattern is invalid or unsupported.

``` rust
use laravel::validation::{Rule, Rules};

let rules = Rules::new().field("code", [Rule::regex(r"\A[A-Z]{3}-[0-9]{4}\z")?]);
```

In a derive attribute, an invalid pattern fails to compile:

[ⓘ](struct.Rule.md)

``` rust
#[derive(laravel::validation::Validate)]
struct Coupon {
    #[validate(regex("["))]
    code: String,
}
```

<a id="method.not_regex"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#918)

#### `pub fn not_regex(pattern: impl AsRef<str>) -> Result<Rule, Error>`

Compiles a [regex](https://docs.rs/regex) that a submitted string or number must not match. A value that’s neither a string nor a number fails, even though the pattern doesn’t match it.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the regex compilation error when the pattern is invalid or unsupported.

``` rust
use laravel::validation::Rule;

let rule = Rule::not_regex(r"(?i)admin|root")?;
```

<a id="method.required"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#929)

#### `pub const fn required() -> Rule`

Requires a value that is present, not null, and not empty. Zero and `false` pass.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("name", [Rule::required(), Rule::string(), Rule::max_length(100)]);
```

<a id="method.filled"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#936)

#### `pub const fn filled() -> Rule`

Requires a nonempty value when the field is submitted. The rule passes when the field is missing.

<a id="method.present"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#942)

#### `pub const fn present() -> Rule`

Requires the field to be submitted. A submitted null or empty value passes.

<a id="method.missing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#948)

#### `pub const fn missing() -> Rule`

Requires the field to be missing. A submitted null fails.

<a id="method.prohibited"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#954)

#### `pub const fn prohibited() -> Rule`

Requires the field to be missing or empty.

<a id="method.accepted"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#960)

#### `pub const fn accepted() -> Rule`

Requires `"yes"`, `"on"`, `"1"`, `1`, `true`, or `"true"`.

<a id="method.declined"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#966)

#### `pub const fn declined() -> Rule`

Requires `"no"`, `"off"`, `"0"`, `0`, `false`, or `"false"`.

<a id="method.current_password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#986)

#### `pub const fn current_password() -> Rule`

Requires the logged-in user’s password, such as on a form that changes it. Guests fail.

The rule checks the session guard’s user, so it reads the request. Validate input with this rule through [`Valid`](../prelude/struct.Valid.md "struct laravel::prelude::Valid") or [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate").

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("current_password", [Rule::required(), Rule::current_password()]);
```

<a id="method.password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1002)

#### `pub const fn password() -> Rule`

Requires a password that meets the application’s [`PasswordRule`](struct.PasswordRule.md "struct laravel::validation::PasswordRule"), such as at least 8 characters with a number. A value that misses several requirements gets a message for each one.

For other requirements on one field, convert a `PasswordRule` instead, as in `Rule::from(PasswordRule::min(12).symbols())`.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("password", [Rule::required(), Rule::password(), Rule::confirmed()]);
```

<a id="method.file"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1017)

#### `pub const fn file() -> Rule`

Requires an uploaded file.

The file rules check the files that the request uploaded under the field’s name. For a list such as `photos[]`, every file must pass. An uploaded file counts as a value for [`Rule::required`](#method.required "associated function laravel::validation::Rule::required") and the other presence rules.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("resume", [Rule::required(), Rule::file(), Rule::max_kilobytes(5120)]);
```

<a id="method.image"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1024)

#### `pub const fn image() -> Rule`

Requires an uploaded JPEG, PNG, GIF, BMP, or WebP image. The rule reads the file’s content, not its name. It rejects SVG, because an SVG file can carry scripts.

<a id="method.mimes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1040)

#### `pub fn mimes(types: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires an uploaded file whose content is one of these types.

Name each type by its extension, such as `pdf` or `zip`, by its MIME type, such as `application/pdf`, or by a family of MIME types, such as `video/*`. Names ignore case, and `jpg` and `jpeg` name the same format. The rule reads the file’s content, not its name, so it can’t recognize formats without a signature, such as plain text or CSV. Use [`Rule::extensions`](#method.extensions "associated function laravel::validation::Rule::extensions") for those formats.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("attachment", [Rule::required(), Rule::mimes(["pdf", "image/*"])]);
```

<a id="method.extensions"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1052)

#### `pub fn extensions( extensions: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires an uploaded file whose name on the user’s computer ends with one of these extensions, in any case. The user chooses the file’s name, so pair this rule with [`Rule::mimes`](#method.mimes "associated function laravel::validation::Rule::mimes") when the format has a signature.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("contacts", [Rule::required(), Rule::extensions(["csv", "txt"])]);
```

<a id="method.min_kilobytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1059)

#### `pub const fn min_kilobytes(min: usize) -> Rule`

Requires an uploaded file of at least this many kilobytes, of 1,024 bytes each. For a list, every file must pass.

<a id="method.max_kilobytes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1066)

#### `pub const fn max_kilobytes(max: usize) -> Rule`

Allows an uploaded file of at most this many kilobytes, of 1,024 bytes each. For a list, every file must pass.

<a id="method.required_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1091)

#### `pub fn required_if( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires a nonempty value when another field has a given value.

A string matches only the exact same string. A boolean or number also matches input that the request decoder reads as that value, such as `"1"` for `1`. The rule passes when the other field is missing. The other `_if` and `_unless` rules treat a missing field as null.

``` rust
use laravel::validation::{Rule, Rules};
use serde_json::json;

let rules = Rules::new()
    .nullable("address")
    .field("address", [Rule::required_if("delivery", "ship")]);

let input = serde_json::from_value(json!({ "delivery": "ship" }))?;

assert!(rules.validate(&input).await.is_err());
```

<a id="method.required_unless"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1097)

#### `pub fn required_unless( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires a nonempty value unless another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.required_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1102)

#### `pub fn required_with( fields: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires a nonempty value when any of the named fields has a nonempty value.

<a id="method.required_with_all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1107)

#### `pub fn required_with_all( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires a nonempty value when all of the named fields have nonempty values.

<a id="method.required_without"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1112)

#### `pub fn required_without( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires a nonempty value when any of the named fields is empty or missing.

<a id="method.required_without_all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1117)

#### `pub fn required_without_all( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires a nonempty value when all of the named fields are empty or missing.

<a id="method.required_if_accepted"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1122)

#### `pub fn required_if_accepted(field: impl Into<String>) -> Rule`

Requires a nonempty value when another field is accepted, as [`Rule::accepted`](#method.accepted "associated function laravel::validation::Rule::accepted") checks.

<a id="method.required_if_declined"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1127)

#### `pub fn required_if_declined(field: impl Into<String>) -> Rule`

Requires a nonempty value when another field is declined, as [`Rule::declined`](#method.declined "associated function laravel::validation::Rule::declined") checks.

<a id="method.prohibited_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1133)

#### `pub fn prohibited_if( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Rejects a nonempty value when another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.prohibited_unless"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1139)

#### `pub fn prohibited_unless( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires an empty value unless another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.prohibited_if_accepted"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1144)

#### `pub fn prohibited_if_accepted(field: impl Into<String>) -> Rule`

Requires an empty value when another field is accepted.

<a id="method.prohibited_if_declined"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1149)

#### `pub fn prohibited_if_declined(field: impl Into<String>) -> Rule`

Requires an empty value when another field is declined.

<a id="method.prohibits"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1154)

#### `pub fn prohibits(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires the named fields to be empty when this field has a nonempty value.

<a id="method.accepted_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1160)

#### `pub fn accepted_if( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires an accepted value, as [`Rule::accepted`](#method.accepted "associated function laravel::validation::Rule::accepted") checks, when another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.declined_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1166)

#### `pub fn declined_if( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires a declined value, as [`Rule::declined`](#method.declined "associated function laravel::validation::Rule::declined") checks, when another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.present_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1172)

#### `pub fn present_if(field: impl Into<String>, value: impl Into<RuleValue>) -> Rule`

Requires the field to be submitted when another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.present_unless"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1178)

#### `pub fn present_unless( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires the field to be submitted unless another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.present_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1183)

#### `pub fn present_with(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires the field to be submitted when any of the named fields is submitted.

<a id="method.present_with_all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1188)

#### `pub fn present_with_all( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires the field to be submitted when all of the named fields are submitted.

<a id="method.missing_if"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1194)

#### `pub fn missing_if(field: impl Into<String>, value: impl Into<RuleValue>) -> Rule`

Requires the field to be missing when another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.missing_unless"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1200)

#### `pub fn missing_unless( field: impl Into<String>, value: impl Into<RuleValue>, ) -> Rule`

Requires the field to be missing unless another field has a given value. The values compare as for [`Rule::required_if`](#method.required_if "associated function laravel::validation::Rule::required_if").

<a id="method.missing_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1205)

#### `pub fn missing_with(values: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires the field to be missing when any of the named fields is submitted.

<a id="method.missing_with_all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1210)

#### `pub fn missing_with_all( values: impl IntoIterator<Item = impl Into<String>>, ) -> Rule`

Requires the field to be missing when all of the named fields are submitted.

<a id="method.min_items"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1222)

#### `pub const fn min_items(min: usize) -> Rule`

Requires at least this many entries in an array or object, or this many uploaded files. Other values fail with the `array` message.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("tags", [Rule::min_items(1), Rule::max_items(10)]);
```

<a id="method.max_items"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1229)

#### `pub const fn max_items(max: usize) -> Rule`

Allows at most this many entries in an array or object, or this many uploaded files. Other values fail with the `array` message.

<a id="method.distinct"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1241)

#### `pub const fn distinct() -> Rule`

Requires the values of a submitted array or object to differ from each other. Any other value fails with the `array` message.

Typed items compare their decoded values, so `1` and `"1"` are the same item in a `Vec<u64>`. Untyped JSON values keep their types, so `1`, `1.0`, and `"1"` all differ in a `serde_json::Value`. Text compares case-sensitively. Items of your own type need `PartialEq`, `Eq`, and `Hash`; without them, validation fails with an error that names the type.

<a id="method.contains"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1258)

#### `pub fn contains(values: impl IntoIterator<Item = impl Into<RuleValue>>) -> Rule`

Requires a submitted array or object to contain every one of these values.

The values compare as for [`Rule::distinct`](#method.distinct "associated function laravel::validation::Rule::distinct"): typed items by their decoded values, untyped JSON values with their types, and text case-sensitively. Objects compare without regard to key order. A value listed twice needs only one match. An empty list accepts any array or object.

``` rust
use laravel::validation::{Rule, Rules};

let rules = Rules::new().field("roles", [Rule::contains(["editor", "reviewer"])]);
let numbers = Rules::new().field("values", [Rule::contains([1, 2])]);
```

<a id="method.doesnt_contain"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1271)

#### `pub fn doesnt_contain( values: impl IntoIterator<Item = impl Into<RuleValue>>, ) -> Rule`

Rejects a submitted array or object that contains any of these values.

The values compare as for [`Rule::contains`](#method.contains "associated function laravel::validation::Rule::contains"). An empty list accepts any array or object. The rule compares an object’s values, not its keys.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("roles", [Rule::doesnt_contain(["admin", "root"])]);
```

<a id="method.list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1294)

#### `pub const fn list() -> Rule`

Requires an array, or an object whose keys count up from zero in submitted order.

Every array and every empty object passes. An object’s numeric keys must be written as plain decimal text, such as `"2"` rather than `"02"`.

``` rust
use laravel::validation::{Rule, Rules, Validate};

#[derive(serde::Deserialize, Validate)]
struct Post {
    #[validate(list, each(required))]
    tags: Vec<String>,
}

let rules = Rules::new().field("tags", [Rule::list()]).each_value("tags", [Rule::required()]);
```

<a id="method.allowed_keys"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1308)

#### `pub fn allowed_keys(keys: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Allows only these keys in a submitted object or array.

Each key is a literal name, so a dot or an asterisk in it doesn’t mean a path or a wildcard. Name array indexes as plain decimal text, such as `"0"`. An empty list accepts only an empty array or object. Custom messages may use the `:values` and `:unexpected` placeholders.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("preferences", [Rule::allowed_keys(["theme", "locale"])]);
```

<a id="method.required_keys"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1322)

#### `pub fn required_keys(keys: impl IntoIterator<Item = impl Into<String>>) -> Rule`

Requires a submitted object or array to have each of these keys.

A key with a null or blank value still counts as present. Keys compare as for [`Rule::allowed_keys`](#method.allowed_keys "associated function laravel::validation::Rule::allowed_keys"). An empty list accepts any array or object. The rule doesn’t run when the field is missing, so add [`Rule::required`](#method.required "associated function laravel::validation::Rule::required") to require the field itself.

``` rust
use laravel::validation::{Rule, Rules};
let rules = Rules::new().field("preferences", [Rule::required(), Rule::required_keys(["theme"])]);
```

<a id="method.custom"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1345)

#### `pub fn custom(rule: impl ValidationRule + 'static) -> Rule`

Wraps an application or package rule so a [`Rules`](struct.Rules.md "struct laravel::validation::Rules") builder can list it with the built-in rules.

``` rust
use laravel::validation::{Field, Rule, RuleError, Rules, ValidationRule};

struct Slug;

impl ValidationRule for Slug {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        match field.value.and_then(|value| value.as_str()) {
            Some(value) if value.chars().all(|c| c.is_ascii_lowercase() || c == '-') => Ok(()),
            _ => Err(field.reject("The :attribute field must be a slug.")),
        }
    }
}

let rules = Rules::new().field("slug", [Rule::bail(), Rule::string(), Rule::custom(Slug)]);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#39)

### `impl Clone for Rule`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#39)

#### `fn clone(&self) -> Rule`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-DatabaseRules-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#586)

### `impl DatabaseRules for Rule`

<a id="method.unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#588)

#### `fn unique<M, C>(column: Column<M, C>) -> Unique`

where M: [Model](../model/trait.Model.md), C: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that no row of the model’s table has in `column`, such as an email address that no other user has. The rule queries the model’s connection. [Read more](trait.DatabaseRules.md#tymethod.unique)

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#597)

#### `fn exists<M, C>(column: Column<M, C>) -> Exists`

where M: [Model](../model/trait.Model.md), C: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that some row of the model’s table has in `column`, such as the ID of a category that exists. The rule queries the model’s connection and decodes the value as the column’s type. If the value doesn’t decode as that type, the rule fails with the type error without querying the database. [Read more](trait.DatabaseRules.md#tymethod.exists)

<a id="method.unique_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#606)

#### `fn unique_in<T>(table: impl Into<String>, column: impl Into<String>) -> Unique`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that no row of a table has in a column, like [`Rule::unique`](trait.DatabaseRules.md#tymethod.unique "associated function laravel::validation::DatabaseRules::unique"), for a table without a model. [Read more](trait.DatabaseRules.md#tymethod.unique_in)

<a id="method.exists_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#614)

#### `fn exists_in<T>(table: impl Into<String>, column: impl Into<String>) -> Exists`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that some row of a table has in a column, like [`Rule::exists`](trait.DatabaseRules.md#tymethod.exists "associated function laravel::validation::DatabaseRules::exists"), for a table without a model. [Read more](trait.DatabaseRules.md#tymethod.exists_in)

<a id="impl-Debug-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#39)

### `impl Debug for Rule`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CExists%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#667)

### `impl From<Exists> for Rule`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#668)

#### `fn from(rule: Exists) -> Self`

Converts to this type from the input type.

<a id="impl-From%3CPasswordRule%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1470)

### `impl From<PasswordRule> for Rule`

Converts password requirements into a rule for one field, in place of the application’s defaults that [`Rule::password`](#method.password "associated function laravel::validation::Rule::password") checks.

``` rust
use laravel::validation::{PasswordRule, Rule, Rules};

let rules = Rules::new().field("password", [Rule::required(), Rule::from(PasswordRule::min(12).symbols())]);
```

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1471)

#### `fn from(rule: PasswordRule) -> Rule`

Converts to this type from the input type.

<a id="impl-From%3CRegex%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1489)

### `impl From<Regex> for Rule`

Converts a [`Regex`](https://docs.rs/laravel-rust/0.1.4/laravel/validation/regex/struct.Regex.html "struct laravel::validation::regex::Regex") you built yourself, such as with [`RegexBuilder`](https://docs.rs/laravel-rust/0.1.4/laravel/validation/regex/struct.RegexBuilder.html "struct laravel::validation::regex::RegexBuilder"), into a rule. Like [`Rule::regex`](#method.regex "associated function laravel::validation::Rule::regex"), the rule passes when the pattern matches anywhere in the text.

``` rust
use laravel::validation::{Rule, regex::RegexBuilder};

let pattern = RegexBuilder::new(r"\A[a-z]+\z").size_limit(1 << 16).build()?;
let rule = Rule::from(pattern);
```

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1490)

#### `fn from(pattern: Regex) -> Rule`

Converts to this type from the input type.

<a id="impl-From%3CUnique%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#656)

### `impl From<Unique> for Rule`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#657)

#### `fn from(rule: Unique) -> Self`

Converts to this type from the input type.

<a id="impl-ValidationRule-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1437)

### `impl ValidationRule for Rule`

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1438)

#### `async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError>`

Checks the submitted field. [Read more](trait.ValidationRule.md#tymethod.validate)

<a id="method.implicit"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1446)

#### `fn implicit(&self) -> bool`

Returns whether the rule also runs on missing values, blank strings, and null on nullable fields. The default implementation returns `false`.
