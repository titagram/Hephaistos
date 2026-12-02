> Laravel Rust 0.1.4 · `laravel::view::Attributes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.Attributes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#33)

[laravel](../index.md)::[view](index.md)

# Struct Attributes 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#33)

``` rust
pub struct Attributes(/* private fields */);
```

The attributes of an element, such as the attributes a component receives. They display as HTML, with each value escaped unless it’s [`Html`](struct.Html.md "struct laravel::view::Html"). In templates, the function is `attributes(..)`.

A component [merges](#method.merge "method laravel::view::Attributes::merge") its defaults with the attributes it receives. Given classes and styles are added to the defaults, and other given attributes replace the defaults.

``` rust
use laravel::view::Attributes;

let mut given = Attributes::new();
given.insert("class", "mr-2")?;
given.insert("type", "submit")?;
given.insert("disabled", true)?;

let mut defaults = Attributes::new();
defaults.insert("type", "button")?;
defaults.insert("class", "btn")?;

assert_eq!(
    given.merge(defaults).to_string(),
    r#"type="submit" class="btn mr-2" disabled"#,
);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#47)

### `impl Attributes`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#50)

#### `pub fn new() -> Attributes`

Creates an empty set of attributes.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#60)

#### `pub fn insert( &mut self, name: &str, value: impl Into<AttributeValue>, ) -> Result<(), Error>`

Sets an attribute. An existing attribute keeps its position, and a new one is added last.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with a `500` when the name isn’t a valid attribute name, such as a name with a space or a quote. Names can’t be escaped, so such a name could inject attributes of its own.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#74)

#### `pub fn get(&self, name: &str) -> Option<&AttributeValue>`

The value of the attribute `name`, or `None` when the attribute isn’t set.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#80)

#### `pub fn has(&self, name: &str) -> bool`

Whether an attribute with this name is set.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#86)

#### `pub const fn is_empty(&self) -> bool`

Whether there are no attributes.

<a id="method.iter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#91)

#### `pub fn iter(&self) -> impl Iterator<Item = (&str, &AttributeValue)>`

The attributes’ names and values, in order.

<a id="method.only"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#97)

#### `pub fn only(&self, names: &[&str]) -> Attributes`

Returns only the attributes with the given names.

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#103)

#### `pub fn except(&self, names: &[&str]) -> Attributes`

Returns the attributes except those with the given names.

<a id="method.merge"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#114)

#### `pub fn merge(&self, defaults: Attributes) -> Attributes`

Returns these attributes merged with a component’s defaults.

A given `class` or `style` is added to its default. Given classes follow the default classes, skipping any that are already there. Given styles follow the default styles, and each style ends with `;`. Other given attributes replace their defaults. The defaults come first, in their order, followed by the remaining given attributes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl Clone for Attributes`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

#### `fn clone(&self) -> Attributes`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl Debug for Attributes`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl Default for Attributes`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

#### `fn default() -> Attributes`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Display-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#140)

### `impl Display for Attributes`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#141)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl Eq for Attributes`

<a id="impl-From%3CAttributes%3E-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#169)

### `impl From<Attributes> for Html`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#170)

#### `fn from(attributes: Attributes) -> Html`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl PartialEq for Attributes`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

#### `fn eq(&self, other: &Attributes) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Attributes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#32)

### `impl StructuralPartialEq for Attributes`
