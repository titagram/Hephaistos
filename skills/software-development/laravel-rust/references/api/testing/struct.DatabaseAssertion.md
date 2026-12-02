> Laravel Rust 0.1.4 · `laravel::testing::DatabaseAssertion` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.DatabaseAssertion.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#179)

[laravel](../index.md)::[testing](index.md)

# Struct DatabaseAssertion 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#179)

``` rust
pub struct DatabaseAssertion { /* private fields */ }
```

A database assertion, from [`InteractsWithDatabase`](trait.InteractsWithDatabase.md "trait laravel::testing::InteractsWithDatabase").

Await the assertion to read the table and check it.

<a id="panics"></a>

## [§](#panics)Panics

Awaiting the assertion panics when it fails, with a message that shows what the table has. It also panics when it can’t read the connection or the table.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseAssertion"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#196)

### `impl DatabaseAssertion`

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#230)

#### `pub fn connection(self, name: impl Into<String>) -> Self`

Read the table from the named connection instead of the default one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-DatabaseAssertion"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#177)

### `impl Debug for DatabaseAssertion`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#177)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-DatabaseAssertion"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#348)

### `impl IntoFuture for DatabaseAssertion`

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#349)

#### `type Output = ()`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#350)

#### `type IntoFuture = Pin<Box<dyn Future<Output = ()> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#352)

#### `fn into_future(self) -> Self::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
