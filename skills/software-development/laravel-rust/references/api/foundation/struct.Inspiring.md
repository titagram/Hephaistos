> Laravel Rust 0.1.4 · `laravel::foundation::Inspiring` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.Inspiring.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#24)

[laravel](../index.md)::[foundation](index.md)

# Struct Inspiring 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#24)

``` rust
pub struct Inspiring { /* private fields */ }
```

Inspiring quotes, each written as `"The quote. - Its author"`.

Every application registers `Inspiring`, so a command or handler can take it as an argument:

``` rust
use laravel::console::{Console, command};
use laravel::container::Inject;
use laravel::foundation::Inspiring;

/// Display an inspiring quote.
#[command("inspire")]
async fn inspire(console: &mut Console, inspiring: Inject<Inspiring>) {
    console.info(inspiring.quote());
}
```

To choose the quotes, register an instance of your own with [`Registrar::instance`](../container/struct.Registrar.md#method.instance "method laravel::container::Registrar::instance").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Inspiring"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#34)

### `impl Inspiring`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#41)

#### `pub fn new(quotes: impl IntoIterator<Item = String>) -> Self`

Create an `Inspiring` with quotes of your own instead of the built-in ones.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when there are no quotes to choose from.

<a id="method.quote"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#53)

#### `pub fn quote(&self) -> &str`

A quote chosen at random.

<a id="method.quotes"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#62)

#### `pub fn quotes(&self) -> &[String]`

Every quote.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Inspiring"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#23)

### `impl Clone for Inspiring`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#23)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Inspiring"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#23)

### `impl Debug for Inspiring`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#23)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Inspiring"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#28)

### `impl Default for Inspiring`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/inspiring.rs#29)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
