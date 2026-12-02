> Laravel Rust 0.1.4 · `laravel::validation::Exists` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Exists.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#53)

[laravel](../index.md)::[validation](index.md)

# Struct Exists 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#53)

``` rust
pub struct Exists(/* private fields */);
```

The builder that [`Rule::exists`](trait.DatabaseRules.md#tymethod.exists "associated function laravel::validation::DatabaseRules::exists") and [`Rule::exists_in`](trait.DatabaseRules.md#tymethod.exists_in "associated function laravel::validation::DatabaseRules::exists_in") return. Use it to filter the rows the rule accepts. It converts into a [`Rule`](struct.Rule.md "struct laravel::validation::Rule").

``` rust
use laravel::db::col;
use laravel::validation::{DatabaseRules, Rule, Rules};

let rules = Rules::new().field(
    "category_id",
    [Rule::exists_in::<i64>("categories", "id").filter(col("active"))],
);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#260)

### `impl Exists`

<a id="method.filter"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#281)

#### `pub fn filter(self, condition: impl IntoCondition) -> Self`

Accepts only the rows that meet `condition`, such as categories that aren’t archived. Like [`Builder::filter`](../db/struct.Builder.md#method.filter "method laravel::db::Builder::filter"), each call adds a condition that must also hold. A `None` condition adds nothing.

``` rust
use laravel::db::col;
use laravel::validation::{DatabaseRules, Rule};

let rule = Rule::exists_in::<i64>("categories", "id").filter(col("archived_at").is_null());
```

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#288)

#### `pub fn message(self, message: impl Into<String>) -> Self`

Replaces the message this rule reports when no matching row exists.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#52)

### `impl Clone for Exists`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#52)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-DatabaseRule-for-Exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#650)

### `impl DatabaseRule for Exists`

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#651)

#### `fn check<'a>( &'a self, field: &'a Field<'a>, ) -> BoxFuture<'a, Result<Option<Message>>>`

Checks the field, and returns the failure’s message, or `None` when the value passes. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/rules/trait.DatabaseRule.html#tymethod.check)

<a id="impl-Debug-for-Exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#52)

### `impl Debug for Exists`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#52)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CExists%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#667)

### `impl From<Exists> for Rule`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/database.rs#668)

#### `fn from(rule: Exists) -> Self`

Converts to this type from the input type.
