> Laravel Rust 0.1.4 · `laravel::db::FromRow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.FromRow.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#65)

[laravel](../index.md)::[db](index.md)

# Trait FromRow 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#65)

``` rust
pub trait FromRow: Sized {
    // Required method
    fn from_row(row: &AnyRow) -> Result<Self, Error>;
}
```

A type that a driver-neutral row maps into, for `select_as`, `cursor_as`, and the query builder’s `get`.

Deriving this trait maps each named field from the column with the same name, and `#[db(rename = "column")]` reads a field from a column with another name. Mapping ignores extra columns. A missing column fails, even for an `Option` field.

`#[db(json)]` deserializes a JSON column into a field that implements `serde::de::DeserializeOwned`. On an `Option<T>` field, both SQL NULL and JSON null read as `None`.

``` rust
use laravel::db;

#[derive(db::FromRow)]
struct User {
    id: i64,
    #[db(rename = "email_address")]
    email: String,
    #[db(json)]
    roles: Vec<String>,
    #[db(json)]
    preferences: Option<serde_json::Value>,
}
```

Every [`Decode`](trait.Decode.md "trait laravel::db::Decode") type maps from a row with exactly one column, so `select_as::<i64>()` reads one value from each row. Use `Option<T>` when the column can be SQL NULL.

A tuple of 1 to 16 [`Decode`](trait.Decode.md "trait laravel::db::Decode") types maps from a row with one column per element, by position. A row with a different number of columns fails.

``` rust
use std::collections::HashMap;

use laravel::db;

let titles: HashMap<String, String> = db::table("roles")
    .select(["name", "title"])
    .get::<(String, String)>()
    .await?
    .into_iter()
    .collect();
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.from_row"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#71)

#### `fn from_row(row: &AnyRow) -> Result<Self, Error>`

Build the value from `row`.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when a column is missing, or a column’s value can’t be decoded.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md), L: [Decode](trait.Decode.md), M: [Decode](trait.Decode.md), N: [Decode](trait.Decode.md), O: [Decode](trait.Decode.md), P: [Decode](trait.Decode.md),

<a id="method.from_row"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row( row: &AnyRow, ) -> Result<(A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K, L, M, N, O)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md), L: [Decode](trait.Decode.md), M: [Decode](trait.Decode.md), N: [Decode](trait.Decode.md), O: [Decode](trait.Decode.md),

<a id="method.from_row-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row( row: &AnyRow, ) -> Result<(A, B, C, D, E, F, G, H, I, J, K, L, M, N, O), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L, M, N\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K, L, M, N)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md), L: [Decode](trait.Decode.md), M: [Decode](trait.Decode.md), N: [Decode](trait.Decode.md),

<a id="method.from_row-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row( row: &AnyRow, ) -> Result<(A, B, C, D, E, F, G, H, I, J, K, L, M, N), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L, M\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K, L, M)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md), L: [Decode](trait.Decode.md), M: [Decode](trait.Decode.md),

<a id="method.from_row-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row( row: &AnyRow, ) -> Result<(A, B, C, D, E, F, G, H, I, J, K, L, M), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K, L\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md), L: [Decode](trait.Decode.md),

<a id="method.from_row-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G, H, I, J, K, L), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J, K\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md), K: [Decode](trait.Decode.md),

<a id="method.from_row-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G, H, I, J, K), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I, J\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I, J)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md), J: [Decode](trait.Decode.md),

<a id="method.from_row-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G, H, I, J), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H, I\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md), I: [Decode](trait.Decode.md),

<a id="method.from_row-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G, H, I), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G, H\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md), H: [Decode](trait.Decode.md),

<a id="method.from_row-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G, H), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F, G\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md), G: [Decode](trait.Decode.md),

<a id="method.from_row-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F, G), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E, F\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md), F: [Decode](trait.Decode.md),

<a id="method.from_row-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E, F), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D, E\> [FromRow](trait.FromRow.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md), E: [Decode](trait.Decode.md),

<a id="method.from_row-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D, E), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C, D\> [FromRow](trait.FromRow.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md), D: [Decode](trait.Decode.md),

<a id="method.from_row-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C, D), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B, C\> [FromRow](trait.FromRow.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md), C: [Decode](trait.Decode.md),

<a id="method.from_row-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B, C), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A, B\> [FromRow](trait.FromRow.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md), B: [Decode](trait.Decode.md),

<a id="method.from_row-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A, B), Error>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

### impl\<A\> [FromRow](trait.FromRow.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Decode](trait.Decode.md),

<a id="method.from_row-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#118)

#### `fn from_row(row: &AnyRow) -> Result<(A,), Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-FromRow-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#88)

### impl\<T\> [FromRow](trait.FromRow.md) for T

where T: [Decode](trait.Decode.md),
