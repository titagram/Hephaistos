> Laravel Rust 0.1.4 · `laravel::model::Faker` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Faker.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#50)

[laravel](../index.md)::[model](index.md)

# Struct Faker 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#50)

``` rust
pub struct Faker { /* private fields */ }
```

A generator of random fake data for a factory’s definition, states, and sequences.

``` rust
#[factory(User)]
pub struct UserFactory;

impl UserFactory {
    fn definition(fake: &mut Faker) -> impl IntoCreate<User> {
        use laravel::time::ToSpan;

        create!(User {
            name: fake.name(),
            email: fake.unique().email(),
            bio: fake.boolean(50).then(|| fake.paragraph()),
            joined_at: fake.past(1.year()),
        })
    }
}
```

Call [`unique`](#method.unique "method laravel::model::Faker::unique") for values that don’t repeat within the application, and [`Faker::seed`](#method.seed "associated function laravel::model::Faker::seed") when you want repeatable values outside [`#[laravel::test]`](crate::test).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Faker"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#127)

### `impl Faker`

<a id="method.seed"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#156)

#### `pub fn seed(seed: u64)`

Seeds the application’s factory [`Faker`](struct.Faker.md "struct laravel::model::Faker") so subsequent calls produce a repeatable sequence of values.

Tests marked with [`#[laravel::test]`](crate::test) seed the faker automatically from the test’s name. Call `Faker::seed` in a seeder or test when you want a specific seed:

``` rust
use laravel::model::Faker;

Faker::seed(42);
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside of an application context.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#164)

#### `pub fn name(&mut self) -> String`

Returns a person’s full name, such as `Ayla Hirthe`.

<a id="method.first_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#169)

#### `pub fn first_name(&mut self) -> String`

Returns a first name.

<a id="method.last_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#174)

#### `pub fn last_name(&mut self) -> String`

Returns a last name.

<a id="method.user_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#179)

#### `pub fn user_name(&mut self) -> String`

Returns a user name, such as `ayla_hirthe`.

<a id="method.email"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#185)

#### `pub fn email(&mut self) -> String`

Returns an email address at `example.com`, `example.org`, or `example.net`, such as `ayla.hirthe@example.net`. These domains can’t receive mail.

<a id="method.word"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#197)

#### `pub fn word(&mut self) -> String`

Returns a lorem ipsum word.

<a id="method.words"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#202)

#### `pub fn words(&mut self, count: usize) -> String`

Returns `count` lorem ipsum words separated by spaces.

<a id="method.slug"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#207)

#### `pub fn slug(&mut self) -> String`

Returns a lowercase hyphen-separated slug of three words, such as `dolor-sit-amet`.

<a id="method.sentence"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#212)

#### `pub fn sentence(&mut self) -> String`

Returns a lorem ipsum sentence of 4 to 10 words.

<a id="method.paragraph"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#217)

#### `pub fn paragraph(&mut self) -> String`

Returns a lorem ipsum paragraph of 3 to 6 sentences.

<a id="method.paragraphs"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#222)

#### `pub fn paragraphs(&mut self, count: usize) -> String`

Returns `count` lorem ipsum paragraphs, separated by blank lines.

<a id="method.number"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#231)

#### `pub fn number<T>(&mut self, range: impl RangeBounds<T>) -> T`

where T: [FakeInteger](trait.FakeInteger.md),

Returns an integer in `range`, such as `fake.number(1..=100)`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the range is empty.

<a id="method.decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#244)

#### `pub fn decimal(&mut self, range: impl RangeBounds<i64>, scale: u8) -> Decimal`

Returns a [`Decimal`](../numeric/struct.Decimal.md "struct laravel::numeric::Decimal") in `range` with `scale` decimal places, such as `fake.decimal(1..=999, 2)`.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when `scale` exceeds 18, either bound of `range` is unbounded or overflows when scaled, or the range is empty.

<a id="method.float"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#276)

#### `pub fn float(&mut self, range: impl RangeBounds<f64>) -> f64`

Returns a floating-point number in `range`, such as `fake.float(0.0..=5.0)`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when either bound of `range` is unbounded or non-finite, or when the range is empty.

<a id="method.boolean"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#300)

#### `pub fn boolean(&mut self, percent: u8) -> bool`

Returns `true` `percent`% of the time, so `fake.boolean(25)` returns `true` once in four calls.

<a id="method.pick"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#310)

#### `pub fn pick<'a, T>(&mut self, items: &'a [T]) -> &'a T`

Returns one of `items`, such as `fake.pick(&["draft", "review", "live"])`.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when `items` is empty.

<a id="method.past"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#321)

#### `pub fn past(&mut self, span: impl Into<ZonedDateTimeArithmetic>) -> Timestamp`

Returns a time within `span` before [`laravel::now()`](../fn.now.md "fn laravel::now"), such as `fake.past(30.days())`.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when `span` reaches beyond the earliest time that a `Timestamp` can hold.

<a id="method.future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#335)

#### `pub fn future(&mut self, span: impl Into<ZonedDateTimeArithmetic>) -> Timestamp`

Returns a time within `span` after [`laravel::now()`](../fn.now.md "fn laravel::now"), such as `fake.future(1.week())`.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when `span` reaches beyond the latest time that a `Timestamp` can hold.

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#350)

#### `pub fn between( &mut self, start: impl Into<Timestamp>, end: impl Into<Timestamp>, ) -> Timestamp`

Returns a time from `start` through `end`, in whole seconds.

Accepts either [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp") or [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime").

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when `start` is after `end`.

<a id="method.past_date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#366)

#### `pub fn past_date(&mut self, span: impl Into<ZonedDateTimeArithmetic>) -> Date`

Returns a calendar [`Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") within `span` before today, such as `fake.past_date(30.days())`.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when `span` reaches beyond the earliest date that a `Date` can hold.

<a id="method.future_date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#380)

#### `pub fn future_date(&mut self, span: impl Into<ZonedDateTimeArithmetic>) -> Date`

Returns a calendar [`Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") within `span` after today, such as `fake.future_date(1.year())`.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when `span` reaches beyond the latest date that a `Date` can hold.

<a id="method.date_between"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#395)

#### `pub fn date_between( &mut self, start: impl Into<Date>, end: impl Into<Date>, ) -> Date`

Returns a calendar [`Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") from `start` through `end`.

Accepts either [`Date`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html "struct laravel::time::civil::Date") or [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime").

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when `start` is after `end`.

<a id="method.company"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#410)

#### `pub fn company(&mut self) -> String`

Returns a company’s name.

<a id="method.city"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#415)

#### `pub fn city(&mut self) -> String`

Returns a city’s name.

<a id="method.state"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#420)

#### `pub fn state(&mut self) -> String`

Returns a state name, such as `Texas`.

<a id="method.postal_code"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#425)

#### `pub fn postal_code(&mut self) -> String`

Returns a postal code.

<a id="method.country"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#430)

#### `pub fn country(&mut self) -> String`

Returns a country name.

<a id="method.country_code"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#435)

#### `pub fn country_code(&mut self) -> String`

Returns a two-letter ISO country code, such as `US`.

<a id="method.street_address"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#440)

#### `pub fn street_address(&mut self) -> String`

Returns a street address, such as `4021 Cassin Lane`.

<a id="method.phone_number"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#451)

#### `pub fn phone_number(&mut self) -> String`

Returns a phone number in the reserved 555 fiction range, such as `(412) 555-0187`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#457)

#### `pub fn url(&mut self) -> String`

Returns an HTTPS URL at `example.com`, `example.org`, or `example.net`, such as `https://dolor.example.com`.

<a id="method.ipv4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#463)

#### `pub fn ipv4(&mut self) -> String`

Returns an IPv4 address in a documentation range (`192.0.2.0/24`, `198.51.100.0/24`, or `203.0.113.0/24`), such as `192.0.2.1`.

<a id="method.ipv6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#472)

#### `pub fn ipv6(&mut self) -> String`

Returns an IPv6 address in the `2001:db8::/32` documentation range.

<a id="method.uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#487)

#### `pub fn uuid(&mut self) -> Uuid`

Returns a random version 4 UUID.

<a id="method.ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#498)

#### `pub fn ulid(&mut self) -> Ulid`

Returns a random ULID stamped with the application’s current time.

<a id="method.alphanumeric"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#507)

#### `pub fn alphanumeric(&mut self, length: usize) -> String`

Returns a random string of `length` ASCII letters and digits.

<a id="method.unique"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#523)

#### `pub fn unique(&mut self) -> Unique<'_>`

Returns a generator whose values don’t repeat within the application, for columns with a unique index.

After several repeated draws, the generator adds a number to the value, as in `ayla.hirthe.2@example.net`, so it never runs out. [`Unique::number`](struct.Unique.md#method.number "method laravel::model::Unique::number") and [`Unique::alphanumeric`](struct.Unique.md#method.alphanumeric "method laravel::model::Unique::alphanumeric") can’t add a number, so they panic once they’ve returned nearly every possible value. The generator only knows the values it returned, not the rows already in the table.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Faker"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#528)

### `impl Debug for Faker`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#529)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
