> Laravel Rust 0.1.4 · `laravel::model::Stamp` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Stamp.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#201)

[laravel](../index.md)::[model](index.md)

# Struct Stamp 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#201)

``` rust
pub struct Stamp<M> {
    pub name: &'static str,
    pub set: fn(&mut M, Timestamp),
}
```

A timestamp column of a [`Meta`](struct.Meta.md "struct laravel::model::Meta"), with a function that sets the column’s value on a model.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The column’s name.

<a id="structfield.set"></a>

[§](#structfield.set)`set: `[<code>fn</code>](https://doc.rust-lang.org/nightly/std/primitive.fn.html)`(`[<code>&amp;mut M</code>](https://doc.rust-lang.org/nightly/std/primitive.reference.html)`, `[<code>Timestamp</code>](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html)`)`

Sets the model’s field to a time.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Stamp%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#240)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Stamp](struct.Stamp.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#241)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
