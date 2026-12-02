> Laravel Rust 0.1.4 · `laravel::model::ModelNotFound` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.ModelNotFound.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#328)

[laravel](../index.md)::[model](index.md)

# Struct ModelNotFound 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#328)

``` rust
pub struct ModelNotFound {
    pub model: &'static str,
    pub key: Option<String>,
}
```

The error when no row matches a lookup that requires one, such as `User::find_or_fail` or a query’s `first_or_fail`.

The error responds with a `404`. A JSON response’s message names the model, and also the key when the lookup was by key. An HTML error page says “Not Found”.

<a id="fields"></a>

## Fields

<a id="structfield.model"></a>

[§](#structfield.model)`model: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The model’s name, such as `User`.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The key that matched no row, or `None` when the lookup was a query’s `first_or_fail`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ModelNotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#326)

### `impl Clone for ModelNotFound`

<a id="method.clone"></a>



#### `fn clone(&self) -> ModelNotFound`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ModelNotFound"></a>



### `impl Debug for ModelNotFound`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ModelNotFound"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#351)

### `impl Display for ModelNotFound`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/mod.rs#352)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ModelNotFound"></a>



### `impl Eq for ModelNotFound`

<a id="impl-Error-for-ModelNotFound"></a>



### `impl Error for ModelNotFound`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)

<a id="impl-PartialEq-for-ModelNotFound"></a>



### `impl PartialEq for ModelNotFound`

<a id="method.eq"></a>



#### `fn eq(&self, other: &ModelNotFound) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ModelNotFound"></a>



### `impl StructuralPartialEq for ModelNotFound`
