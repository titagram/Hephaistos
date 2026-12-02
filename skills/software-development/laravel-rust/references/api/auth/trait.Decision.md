> Laravel Rust 0.1.4 · `laravel::auth::Decision` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.Decision.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#99)

[laravel](../index.md)::[auth](index.md)

# Trait Decision 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#99)

``` rust
pub trait Decision: Send {
    // Required method
    fn into_access(self) -> Result<Access, Error>;
}
```

What a [policy](attr.policy.md "attr laravel::auth::policy") method returns: `bool`, [`Access`](struct.Access.md "struct laravel::auth::Access"), or a `laravel::Result` of either.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#105)

#### `fn into_access(self) -> Result<Access, Error>`

Converts the decision into an [`Access`](struct.Access.md "struct laravel::auth::Access").

<a id="errors"></a>

##### [§](#errors)Errors

Returns the policy method’s error when the method failed to decide.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Decision-for-bool"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#112)

### `impl Decision for bool`

<a id="method.into_access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#113)

#### `fn into_access(self) -> Result<Access, Error>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#132)

### impl\<T\> [Decision](trait.Decision.md) for [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>

where T: [Decision](trait.Decision.md),

<a id="method.into_access-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#133)

#### `fn into_access(self) -> Result<Access, Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Decision-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#122)

### `impl Decision for Access`
