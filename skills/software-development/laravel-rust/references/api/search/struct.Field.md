> Laravel Rust 0.1.4 · `laravel::search::Field` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Field.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#65)

[laravel](../index.md)::[search](index.md)

# Struct Field 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#65)

``` rust
pub struct Field {
    pub name: &'static str,
    pub kind: Kind,
    pub optional: bool,
    pub text: Option<Text>,
    pub weight: u32,
    pub filter: bool,
    pub sort: bool,
}
```

A field marked `#[search(..)]`, with the roles its marks give it.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The column’s name.

<a id="structfield.kind"></a>

[§](#structfield.kind)`kind: `[<code>Kind</code>](enum.Kind.md)

The type of the field’s values, from the field’s Rust type.

<a id="structfield.optional"></a>

[§](#structfield.optional)`optional: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the field’s type is an `Option`.

<a id="structfield.text"></a>

[§](#structfield.text)`text: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Text</code>](enum.Text.md)`>`

How a search matches the field as text, or `None` when it doesn’t.

<a id="structfield.weight"></a>

[§](#structfield.weight)`weight: `[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)

How much a match in this field counts against matches in other text fields. The default is 1.

<a id="structfield.filter"></a>

[§](#structfield.filter)`filter: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether a search may filter on the field.

<a id="structfield.sort"></a>

[§](#structfield.sort)`sort: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether a search may order by the field.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl Clone for Field`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

#### `fn clone(&self) -> Field`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl Copy for Field`

<a id="impl-Debug-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl Debug for Field`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl Eq for Field`

<a id="impl-PartialEq-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl PartialEq for Field`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

#### `fn eq(&self, other: &Field) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#64)

### `impl StructuralPartialEq for Field`
