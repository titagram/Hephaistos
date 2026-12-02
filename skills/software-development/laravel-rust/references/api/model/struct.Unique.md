> Laravel Rust 0.1.4 · `laravel::model::Unique` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Unique.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#547)

[laravel](../index.md)::[model](index.md)

# Struct Unique 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#547)

``` rust
pub struct Unique<'a>(/* private fields */);
```

The generator that [`Faker::unique`](struct.Faker.md#method.unique "method laravel::model::Faker::unique") returns.

It has the methods of [`Faker`](struct.Faker.md "struct laravel::model::Faker") whose values can fill a column with a unique index. Each method returns a value that it hasn’t returned before in the application.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#555)

### `impl Unique<'_>`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#557)

#### `pub fn name(&mut self) -> String`

Returns a person’s full name.

<a id="method.first_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#562)

#### `pub fn first_name(&mut self) -> String`

Returns a first name.

<a id="method.last_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#569)

#### `pub fn last_name(&mut self) -> String`

Returns a last name.

<a id="method.user_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#574)

#### `pub fn user_name(&mut self) -> String`

Returns a user name.

<a id="method.email"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#579)

#### `pub fn email(&mut self) -> String`

Returns an email address at `example.com`, `example.org`, or `example.net`.

<a id="method.word"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#587)

#### `pub fn word(&mut self) -> String`

Returns a lorem ipsum word.

<a id="method.slug"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#592)

#### `pub fn slug(&mut self) -> String`

Returns a lowercase hyphen-separated slug of three words, such as `dolor-sit-amet`.

<a id="method.company"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#597)

#### `pub fn company(&mut self) -> String`

Returns a company’s name.

<a id="method.phone_number"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#602)

#### `pub fn phone_number(&mut self) -> String`

Returns a phone number.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#609)

#### `pub fn url(&mut self) -> String`

Returns a website’s URL.

<a id="method.alphanumeric"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#619)

#### `pub fn alphanumeric(&mut self, length: usize) -> String`

Returns a random string of `length` letters and digits.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when 1,000 draws in a row repeat strings it already returned, such as after it returned most of the 62 strings of length 1.

<a id="method.number"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#635)

#### `pub fn number<T>(&mut self, range: impl RangeBounds<T>) -> T`

where T: [FakeInteger](trait.FakeInteger.md),

Returns an integer in `range`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when it has already returned every integer in the range.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#546)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Unique](struct.Unique.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/faker.rs#546)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
