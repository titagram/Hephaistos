> Laravel Rust 0.1.4 · `laravel::feature::Everyone` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.Everyone.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1069)

[laravel](../index.md)::[feature](index.md)

# Struct Everyone 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1069)

``` rust
pub struct Everyone(/* private fields */);
```

Changes to a feature’s stored values for every scope, from [`everyone`](fn.everyone.md "fn laravel::feature::everyone").

Scopes without a stored value still resolve the feature on their next check, so also change the feature’s function when a rollout is final.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Everyone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1071)

### `impl Everyone`

<a id="method.activate"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1081)

#### `pub async fn activate<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_Activate,

Store `true` over every stored value.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if called outside an application context.

<a id="method.activate_with"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1096)

#### `pub async fn activate_with<F, T>( &self, feature: F, value: T, ) -> Result<(), Error>`

where F: \_\_ActivateWith\<T\>,

Store `Some(value)` over every stored value.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error if the value doesn’t serialize, if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if called outside an application context.

<a id="method.deactivate"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1110)

#### `pub async fn deactivate<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_Flag,

Store the inactive value, `false` or `None`, over every stored value.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if called outside an application context.

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1123)

#### `pub async fn forget<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_Flag,

Delete every stored value of the feature, so every scope resolves it again.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if called outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Everyone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1068)

### `impl Debug for Everyone`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1068)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
