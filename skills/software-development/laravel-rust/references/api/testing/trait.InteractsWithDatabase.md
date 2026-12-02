> Laravel Rust 0.1.4 · `laravel::testing::InteractsWithDatabase` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/trait.InteractsWithDatabase.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#71)

[laravel](../index.md)::[testing](index.md)

# Trait InteractsWithDatabase 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#71)

``` rust
pub trait InteractsWithDatabase {
    // Required methods
    fn seed<S, F>(&self, seeder: S) -> impl Future<Output = ()> + Send + 'static
       where S: FnOnce() -> F + Send + 'static,
             F: Future<Output = Result<()>> + Send + 'static;
    fn assert_database_has(
        &self,
        table: &str,
        columns: impl Serialize,
    ) -> DatabaseAssertion;
    fn assert_database_missing(
        &self,
        table: &str,
        columns: impl Serialize,
    ) -> DatabaseAssertion;
    fn assert_database_count(
        &self,
        table: &str,
        count: u64,
    ) -> DatabaseAssertion;
    fn assert_model_exists<M: Model>(&self, model: &M) -> DatabaseAssertion;
    fn assert_model_missing<M: Model>(&self, model: &M) -> DatabaseAssertion;

    // Provided method
    fn assert_database_empty(&self, table: &str) -> DatabaseAssertion { ... }
}
```

Asserts what a test left in the database, such as the rows a request inserted.

Each method returns a [`DatabaseAssertion`](struct.DatabaseAssertion.md "struct laravel::testing::DatabaseAssertion") to await. The assertion reads the table when you await it, on the writer of the default connection. To read another connection, name it with [`DatabaseAssertion::connection`](struct.DatabaseAssertion.md#method.connection "method laravel::testing::DatabaseAssertion::connection"):

``` rust
use laravel::testing::{InteractsWithDatabase, MakesHttpRequests};
use serde_json::json;

app.post("/imports/7/cancel").await.assert_redirect();

app.assert_database_has("imports", json!({ "id": 7, "status": "failed", "failed_at": null }))
    .await;
app.assert_database_empty("import_chunks").await;
app.assert_database_count("audits", 1).connection("reporting").await;
```

[`assert_model_exists`](#tymethod.assert_model_exists "method laravel::testing::InteractsWithDatabase::assert_model_exists") and [`assert_model_missing`](#tymethod.assert_model_missing "method laravel::testing::InteractsWithDatabase::assert_model_missing") look up a model’s row by its key, on the model’s own connection:

``` rust
let post = Post::factory().create().await?;

app.delete(format!("/posts/{}", post.id)).await.assert_redirect();

app.assert_model_missing(&post).await;
```

The columns to match are a JSON object, or anything that serializes as one. The assertion compares each value with the column’s value as the database writes it as text:

- `null` matches SQL NULL.
- A string matches exactly, so write a date or timestamp in the database’s own format.
- A number matches the same number, so `19.99` matches a decimal column’s `19.990`.
- `true` matches `true`, `t`, or `1`, and `false` matches `false`, `f`, or `0`.
- An array or object matches the same JSON, in any key order and spacing.

<a id="panics"></a>

## [§](#panics)Panics

Each method panics when the table or a column name isn’t a valid identifier, or when the columns aren’t an object. Awaiting the assertion panics when it fails, or when it can’t read the connection or the table.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.seed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#92)

#### `fn seed<S, F>(&self, seeder: S) -> impl Future<Output = ()> + Send + 'static`

where S: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run a seeder in the test’s transaction, so its rows roll back when the test ends.

``` rust
app.seed(posts).await;
```

The call is a seeding run of its own, so each [`#[seeder]`](../db/attr.seeder.md "attr laravel::db::seeder") that the seeder calls runs at most once. Seeders that already ran don’t run again, whether they seeded the test’s database through [`seed_once`](../foundation/struct.ApplicationBuilder.md#method.seed_once "method laravel::foundation::ApplicationBuilder::seed_once") or ran earlier in the test.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Awaiting the returned future panics when the seeder fails, or when the application doesn’t [refresh the database](../foundation/struct.ApplicationBuilder.md#method.refresh_database "method laravel::foundation::ApplicationBuilder::refresh_database").

<a id="tymethod.assert_database_has"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#99)

#### `fn assert_database_has( &self, table: &str, columns: impl Serialize, ) -> DatabaseAssertion`

Assert that the table has a row whose columns have the given values.

<a id="tymethod.assert_database_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#103)

#### `fn assert_database_missing( &self, table: &str, columns: impl Serialize, ) -> DatabaseAssertion`

Assert that the table has no row whose columns have the given values.

<a id="tymethod.assert_database_count"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#107)

#### `fn assert_database_count(&self, table: &str, count: u64) -> DatabaseAssertion`

Assert that the table has exactly `count` rows.

<a id="tymethod.assert_model_exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#117)

#### `fn assert_model_exists<M: Model>(&self, model: &M) -> DatabaseAssertion`

Assert that the model’s table, on the model’s connection, has a row with the model’s key.

<a id="tymethod.assert_model_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#121)

#### `fn assert_model_missing<M: Model>(&self, model: &M) -> DatabaseAssertion`

Assert that the model’s table, on the model’s connection, has no row with the model’s key.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.assert_database_empty"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#111)

#### `fn assert_database_empty(&self, table: &str) -> DatabaseAssertion`

Assert that the table has no rows.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-InteractsWithDatabase-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#124)

### `impl InteractsWithDatabase for Application`
