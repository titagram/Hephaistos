> Laravel Rust 0.1.4 · `laravel::prelude::OrAbort` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.OrAbort.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#875)

[laravel](../index.md)::[prelude](index.md)

# Trait OrAbort 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#875)

``` rust
pub trait OrAbort<T> {
    // Required method
    fn or_abort(self, status: impl IntoStatusCode) -> Result<T, Error>;
}
```

Converts a missing value into an HTTP error.

``` rust
use laravel::OrAbort;

fn show(id: u64) -> laravel::Result<String> {
    find(id).or_abort(404)
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.or_abort"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#885)

#### `fn or_abort(self, status: impl IntoStatusCode) -> Result<T, Error>`

Returns the value, or an HTTP error with the given status when there’s no value.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an HTTP error with the status when there’s no value.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a status code, even when there’s a value.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-OrAbort%3CT%3E-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#888)

### impl\<T\> [OrAbort](../trait.OrAbort.md)\<T\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

<a id="method.or_abort"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#890)

#### `fn or_abort(self, status: impl IntoStatusCode) -> Result<T, Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
