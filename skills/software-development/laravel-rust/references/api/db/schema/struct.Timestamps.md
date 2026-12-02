> Laravel Rust 0.1.4 · `laravel::db::schema::Timestamps` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/struct.Timestamps.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#705)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Struct Timestamps 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#705)

``` rust
pub struct Timestamps<'b> { /* private fields */ }
```

The `created_at` and `updated_at` columns that [`Blueprint::timestamps`](struct.Blueprint.md#method.timestamps "method laravel::db::schema::Blueprint::timestamps") adds.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#709)

### `impl Timestamps<'_>`

<a id="method.precision"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#712)

#### `pub fn precision(&mut self, precision: u8) -> &mut Timestamps<'_>`

Set the number of fractional digits of seconds that both columns keep, such as 6 for microseconds.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#704)

### impl\<'b\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Timestamps](struct.Timestamps.md)\<'b\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#704)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
