> Laravel Rust 0.1.4 · `laravel::db::Value` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.Value.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#47)

[laravel](../index.md)::[db](index.md)

# Enum Value 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#47)

``` rust
#[non_exhaustive]pub enum Value<'a> {
    Boolean(Option<bool>),
    SmallInteger(Option<i16>),
    Integer(Option<i32>),
    BigInteger(Option<i64>),
    UnsignedInteger(Option<u64>),
    Real(Option<f32>),
    Double(Option<f64>),
    Text(Option<Cow<'a, str>>),
    Binary(Option<Cow<'a, [u8]>>),
    Date(Option<Date>),
    Time(Option<Time>),
    DateTime(Option<DateTime>),
    Timestamp(Option<Timestamp>),
    Decimal(Option<Cow<'a, Decimal>>),
    Json(Option<EncodedJson>),
    Uuid(Option<Uuid>),
    Ulid(Option<Ulid>),
    Vector(Option<Cow<'a, [f32]>>),
}
```

A value to bind to a driver-neutral query, which keeps its SQL type even when it’s NULL.

Every type `AnyQuery::bind` and `db::query!` accept converts into a `Value`, including references and `Option`s, with `None` as a typed NULL. Bytes bind as binary. Collections of [`JsonElement`](trait.JsonElement.md "trait laravel::db::JsonElement") types, and types that derive `db::Json`, bind as JSON. A `Value` can’t be a native PostgreSQL array, so bind a collection as JSON or spread it into parameters with `{...values}`.

Dates and times keep their instant, not the timezone they were shown in. A value stored without a timezone is a UTC time, because `SQLx` runs connections in UTC, so keep MySQL’s session `time_zone` at `+00:00`. PostgreSQL and MySQL keep times to the microsecond, and SQLite’s text format keeps nanoseconds.

``` rust
use laravel::db::Value;

let text: Value = "hello".into();
let null: Value = None::<i64>.into();
```

``` rust
use laravel::{db, numeric::Decimal, time::{Timestamp, civil::Date}};

let day: Date = "2024-02-29".parse()?;
let created_at: Timestamp = "2024-02-29T15:30:00Z".parse()?;
let amount: Decimal = "19.99".parse()?;

db::query!("INSERT INTO orders (day, created_at, amount) VALUES ({day}, {created_at}, {amount})")
    .insert()
    .await?;
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Boolean"></a>

### Boolean([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html)\>)

Boolean or SQL NULL.

<a id="variant.SmallInteger"></a>

### SmallInteger([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[i16](https://doc.rust-lang.org/nightly/std/primitive.i16.html)\>)

Signed 16-bit integer or SQL NULL.

<a id="variant.Integer"></a>

### Integer([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[i32](https://doc.rust-lang.org/nightly/std/primitive.i32.html)\>)

Signed 32-bit integer or SQL NULL.

<a id="variant.BigInteger"></a>

### BigInteger([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[i64](https://doc.rust-lang.org/nightly/std/primitive.i64.html)\>)

Signed 64-bit integer or SQL NULL.

<a id="variant.UnsignedInteger"></a>

### UnsignedInteger([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[u64](https://doc.rust-lang.org/nightly/std/primitive.u64.html)\>)

Unsigned integer or SQL NULL. PostgreSQL and SQLite reject values above `i64::MAX`.

<a id="variant.Real"></a>

### Real([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[f32](https://doc.rust-lang.org/nightly/std/primitive.f32.html)\>)

32-bit floating-point value or SQL NULL.

<a id="variant.Double"></a>

### Double([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[f64](https://doc.rust-lang.org/nightly/std/primitive.f64.html)\>)

64-bit floating-point value or SQL NULL.

<a id="variant.Text"></a>

### Text([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>\>)

Unicode text or SQL NULL.

<a id="variant.Binary"></a>

### Binary([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\]\>\>)

Binary bytes or SQL NULL.

<a id="variant.Date"></a>

### Date([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Date](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Date.html)\>)

A calendar date, without a time or timezone.

<a id="variant.Time"></a>

### Time([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Time](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.Time.html)\>)

A time of day, not an elapsed duration.

<a id="variant.DateTime"></a>

### DateTime([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[DateTime](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.DateTime.html)\>)

A local date-time without a timezone.

<a id="variant.Timestamp"></a>

### Timestamp([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Timestamp](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)\>)

An instant on the UTC timeline.

<a id="variant.Decimal"></a>

### Decimal([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, [Decimal](../numeric/struct.Decimal.md)\>\>)

An exact decimal. SQLite encodes this as text and requires TEXT-affinity storage.

<a id="variant.Json"></a>

### Json([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[EncodedJson](struct.EncodedJson.md)\>)

JSON or SQL NULL. Build it with [`Value::json`](#method.json "associated function laravel::db::Value::json"). If serialization failed, the query returns that error when it executes.

<a id="variant.Uuid"></a>

### Uuid([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Uuid](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Uuid.html)\>)

A UUID, native on PostgreSQL and text on MySQL and SQLite.

<a id="variant.Ulid"></a>

### Ulid([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Ulid](https://docs.rs/laravel-rust/0.1.4/laravel/str/struct.Ulid.html)\>)

A ULID stored as text.

<a id="variant.Vector"></a>

### Vector([Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, \[[f32](https://doc.rust-lang.org/nightly/std/primitive.f32.html)\]\>\>)

A vector embedding or SQL NULL, on PostgreSQL with pgvector and on MariaDB 11.7 or later.

Raw SQL binds it as a `vector` on PostgreSQL and as packed floats on MariaDB, which both read without a cast, as in `INSERT INTO posts (embedding) VALUES ($1)` or `ORDER BY embedding <=> $1`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#91)

### `impl Value<'_>`

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#95)

#### `pub fn json(value: impl Serialize) -> Value<'_>`

Bind any serializable value as JSON, such as a JSON scalar, bytes as a JSON array, or a struct that doesn’t derive `db::Json`. If serialization fails, the query returns the error when it runs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

### impl\<'a\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Value](enum.Value.md)\<'a\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

#### `fn clone(&self) -> Value<'a>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Value](enum.Value.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#369)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Decimal](../numeric/struct.Decimal.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#370)

#### `fn from(value: &&'a Decimal) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#251)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Encrypted](../crypt/struct.Encrypted.md)\<T\>\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#252)

#### `fn from(value: &&'a Encrypted<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#418)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Value](enum.Value.md)\<'a\>

where T: [Nullable](trait.Nullable.md), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](enum.Value.md)\<'a\>\>,

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#422)

#### `fn from(value: &&'a Option<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [PasswordHash](../hash/struct.PasswordHash.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: &&'a PasswordHash) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#167)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Provider](../auth/social/struct.Provider.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#168)

#### `fn from(provider: &&'a Provider) -> Self`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [RememberToken](../auth/struct.RememberToken.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: &&'a RememberToken) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn from(value: &&'a String) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\>\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn from(value: &&'a Vec<u8>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#393)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Vector](struct.Vector.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#394)

#### `fn from(value: &&'a Vector) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\]\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn from(value: &&'a [u8]) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn from(value: &&'a str) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

### `impl From<&&Date> for Value<'_>`

<a id="method.from-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

#### `fn from(value: &&Date) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

### `impl From<&&DateTime> for Value<'_>`

<a id="method.from-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

#### `fn from(value: &&DateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&&IpAddr> for Value<'_>`

<a id="method.from-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &&IpAddr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&&Ipv4Addr> for Value<'_>`

<a id="method.from-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &&Ipv4Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&&Ipv6Addr> for Value<'_>`

<a id="method.from-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &&Ipv6Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#122)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#123)

#### `fn from(value: &&Json<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#210)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[MorphType](../model/struct.MorphType.md)\<E\>\> for [Value](enum.Value.md)\<'\_\>

<a id="method.from-17"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#211)

#### `fn from(value: &&MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

### `impl From<&&Time> for Value<'_>`

<a id="method.from-18"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

#### `fn from(value: &&Time) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

### `impl From<&&Timestamp> for Value<'_>`

<a id="method.from-19"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

#### `fn from(value: &&Timestamp) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

### `impl From<&&Ulid> for Value<'_>`

<a id="method.from-20"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

#### `fn from(value: &&Ulid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

### `impl From<&&Uuid> for Value<'_>`

<a id="method.from-21"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

#### `fn from(value: &&Uuid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#98)

### `impl From<&&Value> for Value<'_>`

<a id="method.from-22"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#99)

#### `fn from(value: &&Value) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-23"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

#### `fn from(value: &&Vec<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#292)

### `impl From<&&ZonedDateTime> for Value<'_>`

<a id="method.from-24"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#293)

#### `fn from(value: &&ZonedDateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-25"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

#### `fn from(value: &&[T; N]) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-26"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

#### `fn from(value: &&[T]) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

### `impl From<&&bool> for Value<'_>`

<a id="method.from-27"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

#### `fn from(value: &&bool) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

### `impl From<&&f32> for Value<'_>`

<a id="method.from-28"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

#### `fn from(value: &&f32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

### `impl From<&&f64> for Value<'_>`

<a id="method.from-29"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

#### `fn from(value: &&f64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

### `impl From<&&i8> for Value<'_>`

<a id="method.from-30"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

#### `fn from(value: &&i8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

### `impl From<&&i16> for Value<'_>`

<a id="method.from-31"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

#### `fn from(value: &&i16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

### `impl From<&&i32> for Value<'_>`

<a id="method.from-32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

#### `fn from(value: &&i32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

### `impl From<&&i64> for Value<'_>`

<a id="method.from-33"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

#### `fn from(value: &&i64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

### `impl From<&&u8> for Value<'_>`

<a id="method.from-34"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

#### `fn from(value: &&u8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

### `impl From<&&u16> for Value<'_>`

<a id="method.from-35"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

#### `fn from(value: &&u16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

### `impl From<&&u32> for Value<'_>`

<a id="method.from-36"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

#### `fn from(value: &&u32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

### `impl From<&&u64> for Value<'_>`

<a id="method.from-37"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

#### `fn from(value: &&u64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

### `impl From<&&usize> for Value<'_>`

<a id="method.from-38"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

#### `fn from(value: &&usize) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#363)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Decimal](../numeric/struct.Decimal.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-39"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#364)

#### `fn from(value: &'a Decimal) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#245)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Encrypted](../crypt/struct.Encrypted.md)\<T\>\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-40"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#246)

#### `fn from(value: &'a Encrypted<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#409)

### impl\<'a, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Value](enum.Value.md)\<'a\>

where T: [Nullable](trait.Nullable.md), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](enum.Value.md)\<'a\>\>,

<a id="method.from-41"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#413)

#### `fn from(value: &'a Option<T>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [PasswordHash](../hash/struct.PasswordHash.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-42"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: &'a PasswordHash) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#161)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Provider](../auth/social/struct.Provider.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-43"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#162)

#### `fn from(provider: &'a Provider) -> Self`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [RememberToken](../auth/struct.RememberToken.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-44"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: &'a RememberToken) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-45"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn from(value: &'a String) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\>\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-46"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn from(value: &'a Vec<u8>) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#387)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Vector](struct.Vector.md)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-47"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#388)

#### `fn from(value: &'a Vector) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#512)

### impl\<'a, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-48"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#513)

#### `fn from(value: &'a [u8; N]) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\]\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-49"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn from(value: &'a [u8]) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [Value](enum.Value.md)\<'a\>

<a id="method.from-50"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn from(value: &'a str) -> Value<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

### `impl From<&Date> for Value<'_>`

<a id="method.from-51"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

#### `fn from(value: &Date) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

### `impl From<&DateTime> for Value<'_>`

<a id="method.from-52"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

#### `fn from(value: &DateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&IpAddr> for Value<'_>`

<a id="method.from-53"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &IpAddr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&Ipv4Addr> for Value<'_>`

<a id="method.from-54"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &Ipv4Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<&Ipv6Addr> for Value<'_>`

<a id="method.from-55"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: &Ipv6Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#116)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-56"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#117)

#### `fn from(value: &Json<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#204)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[MorphType](../model/struct.MorphType.md)\<E\>\> for [Value](enum.Value.md)\<'\_\>

<a id="method.from-57"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#205)

#### `fn from(value: &MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#63)

### `impl From<&RunId> for Value<'_>`

<a id="method.from-58"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#64)

#### `fn from(id: &RunId) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

### `impl From<&Time> for Value<'_>`

<a id="method.from-59"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

#### `fn from(value: &Time) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

### `impl From<&Timestamp> for Value<'_>`

<a id="method.from-60"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

#### `fn from(value: &Timestamp) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

### `impl From<&Ulid> for Value<'_>`

<a id="method.from-61"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

#### `fn from(value: &Ulid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

### `impl From<&Uuid> for Value<'_>`

<a id="method.from-62"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

#### `fn from(value: &Uuid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#518)

### `impl From<&Value<'_>> for Value<'_>`

<a id="method.from-63"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#519)

#### `fn from(value: &Value<'_>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#92)

### `impl From<&Value> for Value<'_>`

<a id="method.from-64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#93)

#### `fn from(value: &Value) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-65"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#61)

#### `fn from(value: &Vec<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#286)

### `impl From<&ZonedDateTime> for Value<'_>`

<a id="method.from-66"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#287)

#### `fn from(value: &ZonedDateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-67"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#63)

#### `fn from(value: &[T; N]) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-68"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#62)

#### `fn from(value: &[T]) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

### `impl From<&bool> for Value<'_>`

<a id="method.from-69"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

#### `fn from(value: &bool) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

### `impl From<&f32> for Value<'_>`

<a id="method.from-70"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

#### `fn from(value: &f32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

### `impl From<&f64> for Value<'_>`

<a id="method.from-71"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

#### `fn from(value: &f64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

### `impl From<&i8> for Value<'_>`

<a id="method.from-72"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

#### `fn from(value: &i8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

### `impl From<&i16> for Value<'_>`

<a id="method.from-73"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

#### `fn from(value: &i16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

### `impl From<&i32> for Value<'_>`

<a id="method.from-74"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

#### `fn from(value: &i32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

### `impl From<&i64> for Value<'_>`

<a id="method.from-75"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

#### `fn from(value: &i64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

### `impl From<&u8> for Value<'_>`

<a id="method.from-76"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

#### `fn from(value: &u8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

### `impl From<&u16> for Value<'_>`

<a id="method.from-77"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

#### `fn from(value: &u16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

### `impl From<&u32> for Value<'_>`

<a id="method.from-78"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

#### `fn from(value: &u32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

### `impl From<&u64> for Value<'_>`

<a id="method.from-79"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

#### `fn from(value: &u64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

### `impl From<&usize> for Value<'_>`

<a id="method.from-80"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

#### `fn from(value: &usize) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

### `impl From<Date> for Value<'_>`

<a id="method.from-81"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#266)

#### `fn from(value: Date) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

### `impl From<DateTime> for Value<'_>`

<a id="method.from-82"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#268)

#### `fn from(value: DateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#357)

### `impl From<Decimal> for Value<'_>`

<a id="method.from-83"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#358)

#### `fn from(value: Decimal) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#239)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Encrypted](../crypt/struct.Encrypted.md)\<T\>\> for [Value](enum.Value.md)\<'\_\>

<a id="method.from-84"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/crypt/encrypted.rs#240)

#### `fn from(value: Encrypted<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<IpAddr> for Value<'_>`

<a id="method.from-85"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: IpAddr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<Ipv4Addr> for Value<'_>`

<a id="method.from-86"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: Ipv4Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

### `impl From<Ipv6Addr> for Value<'_>`

<a id="method.from-87"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#224)

#### `fn from(value: Ipv6Addr) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#110)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Json](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Json.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-88"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#111)

#### `fn from(value: Json<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#198)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[MorphType](../model/struct.MorphType.md)\<E\>\> for [Value](enum.Value.md)\<'\_\>

<a id="method.from-89"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#199)

#### `fn from(value: MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#399)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [Nullable](trait.Nullable.md) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](enum.Value.md)\<'\_\>\>,

<a id="method.from-90"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#400)

#### `fn from(value: Option<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

### `impl From<PasswordHash> for Value<'_>`

<a id="method.from-91"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#559)

#### `fn from(value: PasswordHash) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#155)

### `impl From<Provider> for Value<'_>`

<a id="method.from-92"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#156)

#### `fn from(provider: Provider) -> Self`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

### `impl From<RememberToken> for Value<'_>`

<a id="method.from-93"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#560)

#### `fn from(value: RememberToken) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#57)

### `impl From<RunId> for Value<'_>`

<a id="method.from-94"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/id.rs#58)

#### `fn from(id: RunId) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

### `impl From<String> for Value<'_>`

<a id="method.from-95"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#503)

#### `fn from(value: String) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

### `impl From<Time> for Value<'_>`

<a id="method.from-96"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#267)

#### `fn from(value: Time) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

### `impl From<Timestamp> for Value<'_>`

<a id="method.from-97"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#269)

#### `fn from(value: Timestamp) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

### `impl From<Ulid> for Value<'_>`

<a id="method.from-98"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#271)

#### `fn from(value: Ulid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

### `impl From<Uuid> for Value<'_>`

<a id="method.from-99"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#270)

#### `fn from(value: Uuid) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#86)

### `impl From<Value> for Value<'_>`

<a id="method.from-100"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#87)

#### `fn from(value: Value) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#65)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md),

<a id="method.from-101"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#66)

#### `fn from(value: Vec<T>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

### `impl From<Vec<u8>> for Value<'_>`

<a id="method.from-102"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#504)

#### `fn from(value: Vec<u8>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#381)

### `impl From<Vector> for Value<'_>`

<a id="method.from-103"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#382)

#### `fn from(value: Vector) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#280)

### `impl From<ZonedDateTime> for Value<'_>`

<a id="method.from-104"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#281)

#### `fn from(value: ZonedDateTime) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#71)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\> for [Value](enum.Value.md)\<'\_\>

where T: [JsonElement](trait.JsonElement.md), [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html): [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-105"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/json.rs#75)

#### `fn from(value: [T; N]) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

### `impl From<bool> for Value<'_>`

<a id="method.from-106"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#254)

#### `fn from(value: bool) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

### `impl From<f32> for Value<'_>`

<a id="method.from-107"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#264)

#### `fn from(value: f32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

### `impl From<f64> for Value<'_>`

<a id="method.from-108"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#265)

#### `fn from(value: f64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

### `impl From<i8> for Value<'_>`

<a id="method.from-109"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#255)

#### `fn from(value: i8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

### `impl From<i16> for Value<'_>`

<a id="method.from-110"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#256)

#### `fn from(value: i16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

### `impl From<i32> for Value<'_>`

<a id="method.from-111"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#257)

#### `fn from(value: i32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

### `impl From<i64> for Value<'_>`

<a id="method.from-112"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#258)

#### `fn from(value: i64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

### `impl From<u8> for Value<'_>`

<a id="method.from-113"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#259)

#### `fn from(value: u8) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

### `impl From<u16> for Value<'_>`

<a id="method.from-114"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#260)

#### `fn from(value: u16) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

### `impl From<u32> for Value<'_>`

<a id="method.from-115"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#261)

#### `fn from(value: u32) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

### `impl From<u64> for Value<'_>`

<a id="method.from-116"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#262)

#### `fn from(value: u64) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

### `impl From<usize> for Value<'_>`

<a id="method.from-117"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#263)

#### `fn from(value: usize) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

### impl\<'a\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Value](enum.Value.md)\<'a\>

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

#### `fn eq(&self, other: &Value<'a>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#45)

### impl\<'a\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Value](enum.Value.md)\<'a\>
