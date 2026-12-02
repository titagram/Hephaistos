> Laravel Rust 0.1.4 · `laravel::validation::Unique` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Unique.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#32)

[laravel](../index.md)::[validation](index.md)

# Struct Unique 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#32)

``` rust
pub struct Unique { /* private fields */ }
```

The builder that [`Rule::unique`](trait.DatabaseRules.md#tymethod.unique "associated function laravel::validation::DatabaseRules::unique") and [`Rule::unique_in`](trait.DatabaseRules.md#tymethod.unique_in "associated function laravel::validation::DatabaseRules::unique_in") return. Use it to choose a row to skip and to filter the rows the rule checks. It converts into a [`Rule`](struct.Rule.md "struct laravel::validation::Rule").

``` rust
use laravel::db::col;
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field(
    "email",
    [Rule::unique_in::<String>("users", "email")
        .ignore_user()
        .filter(col("deleted_at").is_null())],
);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#118)

### `impl Unique`

<a id="method.ignore"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#142)

#### `pub fn ignore<'a>(self, id: impl Into<Value<'a>>) -> Self`

Skips the row with this ID, such as the team a handler is updating. A null ID, such as `None::<i64>`, skips no row.

``` rust
use laravel::validation::{DatabaseRules, Rule};

let rule = Rule::unique_in::<String>("teams", "name").ignore(team_id);
```

<a id="method.ignore_user"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#154)

#### `pub fn ignore_user(self) -> Self`

Skips the logged-in user’s row, so a user can keep their own email address. For a guest, the rule skips no row.

When the session guard finds users with [`model::Users`](../model/struct.Users.md "struct laravel::model::Users"), the rule finds the row by the user model’s key column. Otherwise, it finds the row by `id`.

<a id="method.ignore_route"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#173)

#### `pub fn ignore_route<P: Model + RouteModel>( self, parameter: impl Into<String>, ) -> Self`

Skips the row of the `P` that this route parameter names, such as `team` in `/teams/{team}`, by `P`’s key column.

The rule finds the model the same way route model binding does, once per request. So it works when the route finds the model by another column, such as a slug.

``` rust
use laravel::validation::{DatabaseRules, Rule};

let rule = Rule::unique_in::<String>("teams", "name").ignore_route::<Team>("team");
```

<a id="method.ignore_column"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#193)

#### `pub fn ignore_column(self, column: impl Into<String>) -> Self`

Finds the skipped row by this column, such as `uuid` or `slug`, instead of `id` or the user model’s key column. The rule compares the column with the ID as given.

<a id="method.filter"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#210)

#### `pub fn filter(self, condition: impl IntoCondition) -> Self`

Checks only the rows that meet `condition`, such as the rows of one team. Like [`Builder::filter`](../db/struct.Builder.md#method.filter "method laravel::db::Builder::filter"), each call adds a condition that must also hold. A `None` condition adds nothing.

``` rust
use laravel::db::col;
use laravel::validation::{DatabaseRules, Rule};

let rule = Rule::unique_in::<String>("members", "email").filter(col("team_id").eq(team_id));
```

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#217)

#### `pub fn message(self, message: impl Into<String>) -> Self`

Replaces the message this rule reports when the value is already taken.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#31)

### `impl Clone for Unique`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#31)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-DatabaseRule-for-Unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#644)

### `impl DatabaseRule for Unique`

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#645)

#### `fn check<'a>( &'a self, field: &'a Field<'a>, ) -> BoxFuture<'a, Result<Option<Message>>>`

Checks the field, and returns the failure’s message, or `None` when the value passes. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/rules/trait.DatabaseRule.html#tymethod.check)

<a id="impl-Debug-for-Unique"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#31)

### `impl Debug for Unique`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#31)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CUnique%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#656)

### `impl From<Unique> for Rule`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#657)

#### `fn from(rule: Unique) -> Self`

Converts to this type from the input type.
