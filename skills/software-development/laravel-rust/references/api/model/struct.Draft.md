> Laravel Rust 0.1.4 · `laravel::model::Draft` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Draft.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#103)

[laravel](../index.md)::[model](index.md)

# Struct Draft 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#103)

``` rust
pub struct Draft<M>(/* private fields */);
```

The columns that a create is about to insert into a row of model `M`, which [`Hooks::creating`](trait.Hooks.md#method.creating "associated function laravel::model::Hooks::creating") reads and changes.

The draft holds the columns that the create’s setters and `fill` set. When the create goes through a relation, such as `user.posts().create()`, it also holds the foreign key.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Draft%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#105)

### impl\<M\> [Draft](struct.Draft.md)\<M\>

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#113)

#### `pub fn get<T>(&self, column: Column<M, T>) -> Option<&T>`

where T: 'static,

Returns the value the insert gives `column`, or `None` when the insert doesn’t set the column.

The draft includes a value from a find-or-create’s condition when a typed column compared it, as in `User::email.eq(email)`. It doesn’t include values that `col(..)` or `db::raw!` compared.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#118)

#### `pub fn set<T>(&mut self, column: Column<M, T>, value: T)`

where T: [IntoExpr](../db/trait.IntoExpr.md) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Inserts `value` into `column`, replacing any value the draft already has for the column.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Draft%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#141)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Draft](struct.Draft.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#142)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Draft%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#135)

### impl\<M\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Draft](struct.Draft.md)\<M\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#136)

#### `fn default() -> Draft<M>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
