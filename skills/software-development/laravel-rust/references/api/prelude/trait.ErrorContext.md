> Laravel Rust 0.1.4 · `laravel::prelude::ErrorContext` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ErrorContext.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#822)

[laravel](../index.md)::[prelude](index.md)

# Trait ErrorContext 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#822)

``` rust
pub trait ErrorContext<T> {
    // Required methods
    fn context(self, context: impl Display) -> Result<T, Error>;
    fn with_context<C>(self, context: impl FnOnce() -> C) -> Result<T, Error>
       where C: Display;
}
```

Attaches developer-facing context to a fallible operation while keeping the original error’s type and caller location.

`ErrorContext` is included in [`laravel::prelude`](index.md).

``` rust
use laravel::prelude::*;

async fn license() -> laravel::Result<String> {
    let license = tokio::fs::read_to_string("license.txt")
        .await
        .context("the license can't be read")?;

    Ok(license)
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#828)

#### `fn context(self, context: impl Display) -> Result<T, Error>`

Converts an error into [`Error`](../struct.Error.md "struct laravel::Error") and attaches `context` as its outer message.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the converted error with `context` attached when `self` is `Err`.

<a id="tymethod.with_context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#835)

#### `fn with_context<C>(self, context: impl FnOnce() -> C) -> Result<T, Error>`

where C: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),

Converts an error into [`Error`](../struct.Error.md "struct laravel::Error") and attaches the context returned by `context`.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the converted error with the computed context attached when `self` is `Err`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#840)

### impl\<T, E\> [ErrorContext](../trait.ErrorContext.md)\<T\> for [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, E\>

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Error](../struct.Error.md)\>,

<a id="method.context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#845)

#### `fn context(self, context: impl Display) -> Result<T, Error>`

<a id="method.with_context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#854)

#### `fn with_context<C>(self, context: impl FnOnce() -> C) -> Result<T, Error>`

where C: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
