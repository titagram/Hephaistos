> Laravel Rust 0.1.4 · `laravel::model::Field` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Field.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#183)

[laravel](../index.md)::[model](index.md)

# Struct Field 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#183)

``` rust
pub struct Field<M> {
    pub name: &'static str,
    pub field: &'static str,
    pub value: for<'a> fn(&'a M) -> Value<'a>,
    pub required: bool,
    pub relations: &'static [&'static str],
}
```

A column of a [`Meta`](struct.Meta.md "struct laravel::model::Meta"), with a function that reads the column’s value from a model.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The column’s name.

<a id="structfield.field"></a>

[§](#structfield.field)`field: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The name of the struct’s field that holds the column.

<a id="structfield.value"></a>

[§](#structfield.value)`value: for<'a> `[<code>fn</code>](https://doc.rust-lang.org/nightly/std/primitive.fn.html)`(`[<code>&amp;'a M</code>](https://doc.rust-lang.org/nightly/std/primitive.reference.html)`) -> `[<code>Value</code>](../db/enum.Value.md)`<'a>`

Reads the model’s value for the column.

<a id="structfield.required"></a>

[§](#structfield.required)`required: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether a create must set the column.

A create must set every column except `Option` columns, `#[default]` columns, the key, and the timestamps.

<a id="structfield.relations"></a>

[§](#structfield.relations)`relations: &'static [&'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)`]`

The `#[belongs_to]` relations that set the column. The error for a missing column names them.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Field%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#234)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Field](struct.Field.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#235)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
