> Laravel Rust 0.1.4 · `laravel::validation::Field` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Field.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#651)

[laravel](../index.md)::[validation](index.md)

# Struct Field 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#651)

``` rust
pub struct Field<'a> {
    pub name: &'a str,
    pub value: Option<&'a InputValue>,
    pub input: &'a IndexMap<String, InputValue>,
    /* private fields */
}
```

A submitted field passed to a validation rule.

A field inside a list uses its submitted keys in its path, such as `users.2.name`. `input` holds the whole input, so a rule can compare the field with other fields.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: &'a `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The field’s dotted path, such as `address.city`.

<a id="structfield.value"></a>

[§](#structfield.value)`value: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<&'a `[<code>InputValue</code>](enum.InputValue.md)`>`

The submitted value, or `None` when the input doesn’t have the field.

<a id="structfield.input"></a>

[§](#structfield.input)`input: &'a `[<code>IndexMap</code>](https://docs.rs/indexmap/2.14.2/x86_64-unknown-linux-gnu/indexmap/map/struct.IndexMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>InputValue</code>](enum.InputValue.md)`>`

The complete input, including fields outside the current list or map entry.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#693)

### impl\<'a\> [Field](struct.Field.md)\<'a\>

<a id="method.label"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#698)

#### `pub fn label(&self) -> String`

Returns the field’s label. A field without a label returns its path in words, so `lastName` and `last_name` both return `last name`. A path with a list index keeps its spelling, such as `members.0.firstName`.

<a id="method.other_label"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#708)

#### `pub fn other_label(&self, name: &str) -> String`

Returns another field’s label. `name` resolves relative to the object that declares this rule, and a serde alias returns the label of the field it belongs to. Like [`label`](#method.label "method laravel::validation::Field::label"), a field without a label returns its full path in words.

<a id="method.reject"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#731)

#### `pub fn reject(&self, message: impl Into<Message>) -> RuleError`

Returns an error that rejects this field with a message template.

The message fills in `:attribute`, `:index`, and `:position`. To fill in other placeholders, pass a [`Message`](struct.Message.md "struct laravel::validation::Message"). Unknown placeholders stay as written. When the rule has a custom message attached with [`Rule::message`](struct.Rule.md#method.message "method laravel::validation::Rule::message"), that template replaces this one.

``` rust
use laravel::validation::{Field, RuleError, ValidationRule};

struct Slug;

impl ValidationRule for Slug {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        Err(field.reject("The :attribute field must be a slug."))
    }
}
```

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#756)

#### `pub fn get(&self, name: &str) -> Option<&'a InputValue>`

Returns another field’s submitted value, or `None` when it’s missing.

`name` resolves relative to the object that declares this rule, so inside a list or map entry it stays within that entry without splitting ancestor keys on `.`. Use dots to reach nested fields. Validation follows declared objects one field at a time, honoring serde aliases without letting a literal dotted key replace a nested field.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>



### impl\<'a\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Field](struct.Field.md)\<'a\>

<a id="method.clone"></a>



#### `fn clone(&self) -> Field<'a>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)



### impl\<'a\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Field](struct.Field.md)\<'a\>



### `impl Debug for Field<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#684)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
