> Laravel Rust 0.1.4 · `laravel::view::ViewError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/enum.ViewError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#116)

[laravel](../index.md)::[view](index.md)

# Enum ViewError 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#116)

``` rust
#[non_exhaustive]pub enum ViewError {
    NotFound {
        name: String,
        tried: Vec<PathBuf>,
    },
    InvalidName {
        name: String,
    },
    UnknownNamespace {
        name: String,
        namespace: String,
    },
    NoEngines {
        name: String,
    },
}
```

Why a view’s file can’t be found.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.NotFound"></a>

### NotFound

No file has the name with any of the extensions.

<a id="variant.NotFound.fields"></a>

#### Fields

<a id="variant.NotFound.field.name"></a>

[§](#variant.NotFound.field.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The view’s name.

<a id="variant.NotFound.field.tried"></a>

[§](#variant.NotFound.field.tried)`tried: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)`>`

The files the finder looked for.

<a id="variant.InvalidName"></a>

### InvalidName

The name is empty, has an empty part such as in `users..index`, or could reach outside its views directory.

<a id="variant.InvalidName.fields"></a>

#### Fields

<a id="variant.InvalidName.field.name"></a>

[§](#variant.InvalidName.field.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name.

<a id="variant.UnknownNamespace"></a>

### UnknownNamespace

The name’s namespace was never registered.

<a id="variant.UnknownNamespace.fields"></a>

#### Fields

<a id="variant.UnknownNamespace.field.name"></a>

[§](#variant.UnknownNamespace.field.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The view’s name.

<a id="variant.UnknownNamespace.field.namespace"></a>

[§](#variant.UnknownNamespace.field.namespace)`namespace: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The view’s namespace.

<a id="variant.NoEngines"></a>

### NoEngines

No engine is registered, so no view can be rendered.

<a id="variant.NoEngines.fields"></a>

#### Fields

<a id="variant.NoEngines.field.name"></a>

[§](#variant.NoEngines.field.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The view’s name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl Clone for ViewError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

#### `fn clone(&self) -> ViewError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl Debug for ViewError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl Display for ViewError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl Eq for ViewError`

<a id="impl-Error-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl Error for ViewError`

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

<a id="impl-PartialEq-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl PartialEq for ViewError`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

#### `fn eq(&self, other: &ViewError) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ViewError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#114)

### `impl StructuralPartialEq for ViewError`
