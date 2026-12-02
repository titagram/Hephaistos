> Laravel Rust 0.1.4 · `laravel::view::AttributeValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/enum.AttributeValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#37)

[laravel](../index.md)::[view](index.md)

# Enum AttributeValue 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#37)

``` rust
pub enum AttributeValue {
    Text(String),
    Html(Html),
    Flag(bool),
}
```

The value of one of an element’s [`Attributes`](struct.Attributes.md "struct laravel::view::Attributes").

<a id="variants"></a>

## Variants

<a id="variant.Text"></a>

### Text([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Text, escaped when it’s displayed.

<a id="variant.Html"></a>

### Html([Html](struct.Html.md))

Markup, displayed as written, except for `"`, which can’t appear in a quoted attribute.

<a id="variant.Flag"></a>

### Flag([bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html))

A flag. `true` displays the attribute’s bare name, such as `disabled`, and `false` leaves the attribute out.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

### `impl Clone for AttributeValue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

#### `fn clone(&self) -> AttributeValue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

### `impl Debug for AttributeValue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

### `impl Eq for AttributeValue`

<a id="impl-From%3C%26str%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#175)

### `impl From<&str> for AttributeValue`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#176)

#### `fn from(text: &str) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#187)

### `impl From<Html> for AttributeValue`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#188)

#### `fn from(html: Html) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-From%3COption%3CT%3E%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#200)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [AttributeValue](enum.AttributeValue.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[AttributeValue](enum.AttributeValue.md)\>,

`None` leaves the attribute out, as `false` does.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#201)

#### `fn from(value: Option<T>) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#181)

### `impl From<String> for AttributeValue`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#182)

#### `fn from(text: String) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-From%3Cbool%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#193)

### `impl From<bool> for AttributeValue`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#194)

#### `fn from(flag: bool) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-PartialEq-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

### `impl PartialEq for AttributeValue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

#### `fn eq(&self, other: &AttributeValue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#36)

### `impl StructuralPartialEq for AttributeValue`
