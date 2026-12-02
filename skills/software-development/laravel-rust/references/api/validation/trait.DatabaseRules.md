> Laravel Rust 0.1.4 · `laravel::validation::DatabaseRules` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.DatabaseRules.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#474)

[laravel](../index.md)::[validation](index.md)

# Trait DatabaseRules 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#474)

``` rust
pub trait DatabaseRules {
    // Required methods
    fn unique<M, C>(column: Column<M, C>) -> Unique
       where M: Model,
             C: DeserializeOwned + Into<Value<'static>>;
    fn exists<M, C>(column: Column<M, C>) -> Exists
       where M: Model,
             C: DeserializeOwned + Into<Value<'static>>;
    fn unique_in<T>(
        table: impl Into<String>,
        column: impl Into<String>,
    ) -> Unique
       where T: DeserializeOwned + Into<Value<'static>>;
    fn exists_in<T>(
        table: impl Into<String>,
        column: impl Into<String>,
    ) -> Exists
       where T: DeserializeOwned + Into<Value<'static>>;
}
```

The rules that query the database: [`Rule::unique`](#tymethod.unique "associated function laravel::validation::DatabaseRules::unique") and [`Rule::exists`](#tymethod.exists "associated function laravel::validation::DatabaseRules::exists") for a model’s column, and [`Rule::unique_in`](#tymethod.unique_in "associated function laravel::validation::DatabaseRules::unique_in") and [`Rule::exists_in`](#tymethod.exists_in "associated function laravel::validation::DatabaseRules::exists_in") for a table without a model. The prelude imports this trait.

``` rust
use laravel::validation::{DatabaseRules, Rule};

let rule = Rule::unique_in::<String>("users", "email");
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#505)

#### `fn unique<M, C>(column: Column<M, C>) -> Unique`

where M: [Model](../model/trait.Model.md), C: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that no row of the model’s table has in `column`, such as an email address that no other user has. The rule queries the model’s connection.

The rule decodes the submitted value as the column’s type and binds it, so form text such as `"42"` matches an integer column. In a derive attribute, the rule decodes the value as the field’s type instead, and a field whose type doesn’t compare with the column’s type doesn’t compile. If the value doesn’t decode, the rule passes, and the field reports its type error. A value the database can’t store, such as a `u64` above `i64::MAX` on PostgreSQL, matches no row, so `unique` passes and `exists` fails without a query. Text comparisons follow the column’s collation.

In a derive attribute, `unique(User::email, ignore = user)` calls [`ignore_user`](struct.Unique.md#method.ignore_user "method laravel::validation::Unique::ignore_user"), and `unique(Team::name, ignore = route("team"))` calls [`ignore_route`](struct.Unique.md#method.ignore_route "method laravel::validation::Unique::ignore_route") for the column’s model. `ignore = user("uuid")` also calls [`ignore_column`](struct.Unique.md#method.ignore_column "method laravel::validation::Unique::ignore_column").

The constructor returns the [`Unique`](struct.Unique.md "struct laravel::validation::Unique") builder, which can skip a row and filter the rows the rule checks. To list the rule with other rules, pass the rules as a tuple.

``` rust
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field(
    "email",
    (Rule::required(), Rule::email(), Rule::unique(User::email).ignore_user()),
);
```

<a id="tymethod.exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#538)

#### `fn exists<M, C>(column: Column<M, C>) -> Exists`

where M: [Model](../model/trait.Model.md), C: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that some row of the model’s table has in `column`, such as the ID of a category that exists. The rule queries the model’s connection and decodes the value as the column’s type. If the value doesn’t decode as that type, the rule fails with the type error without querying the database.

The constructor returns the [`Exists`](struct.Exists.md "struct laravel::validation::Exists") builder, which can filter the rows the rule accepts. To list the rule with other rules, pass the rules as a tuple.

``` rust
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field("category_id", (Rule::required(), Rule::exists(Category::id)));
```

In a derive attribute, a field whose type differs from the column’s type doesn’t compile:

[ⓘ](trait.DatabaseRules.md)

``` rust
#[derive(serde::Deserialize, laravel::validation::Validate)]
struct StorePost {
    #[validate(exists(Category::id))]
    category_id: String,
}
```

<a id="tymethod.unique_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#564)

#### `fn unique_in<T>(table: impl Into<String>, column: impl Into<String>) -> Unique`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that no row of a table has in a column, like [`Rule::unique`](#tymethod.unique "associated function laravel::validation::DatabaseRules::unique"), for a table without a model.

Either name may include a schema, as in `"app.users"`. The rule queries the default connection. `T` is the field’s Rust type, and the rule decodes the submitted value as `T`. Nothing checks `T` against the column’s type. A table or column name that isn’t a plain identifier fails validation with a `500`.

In a derive attribute without a column, as in `unique("posts")`, the column is the field’s Rust name. A serde rename changes only the input name. With a table name, `ignore` names the route’s model, as in `ignore = route::<Team>("team")`.

``` rust
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field(
    "email",
    [Rule::unique_in::<String>("users", "email").ignore_user()],
);
```

<a id="tymethod.exists_in"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#581)

#### `fn exists_in<T>(table: impl Into<String>, column: impl Into<String>) -> Exists`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](../db/enum.Value.md)\<'static\>\>,

Requires a value that some row of a table has in a column, like [`Rule::exists`](#tymethod.exists "associated function laravel::validation::DatabaseRules::exists"), for a table without a model.

Either name may include a schema, as in `"app.categories"`. As for [`Rule::unique_in`](#tymethod.unique_in "associated function laravel::validation::DatabaseRules::unique_in"), the rule queries the default connection and decodes the submitted value as `T`.

``` rust
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field("category_id", [Rule::exists_in::<i64>("categories", "id")]);
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-DatabaseRules-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#586)

### `impl DatabaseRules for Rule`
