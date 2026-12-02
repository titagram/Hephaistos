> Laravel Rust 0.1.4 · `laravel::feature::Features` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/struct.Features.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#901)

[laravel](../index.md)::[feature](index.md)

# Struct Features 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#901)

``` rust
pub struct Features<'a, S> { /* private fields */ }
```

The features of one scope, from [`HasFeatures::features`](trait.HasFeatures.md#method.features "method laravel::feature::HasFeatures::features"), or of a guest, from [`guest`](fn.guest.md "fn laravel::feature::guest").

Each method takes a feature of the scope’s type, which the compiler checks, or an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag"), whose scope type the method checks when it runs.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#905)

### impl\<S\> [Features](struct.Features.md)\<'\_, S\>

where S: [HasFeatures](trait.HasFeatures.md),

<a id="method.active"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#917)

#### `pub async fn active<F>(&self, feature: F) -> Result<bool, Error>`

where F: \_\_For\<S\>,

Whether the feature is active for this scope, meaning its value is `true`, or `Some` for a rich value.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the store or the feature’s function fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if called outside an application context.

<a id="method.value"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#932)

#### `pub async fn value<F>(&self, feature: F) -> Result<<F as __Flag>::Value, Error>`

where F: \_\_For\<S\>,

The feature’s value for this scope, which is `bool`, or `Option<T>` for a rich value.

For an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag"), the value is JSON, and `false` when the feature is inactive.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the same errors as [`active`](#method.active "method laravel::feature::Features::active").

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if called outside an application context.

<a id="method.activate"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#946)

#### `pub async fn activate<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_For\<S\> + \_\_Activate,

Store `true` for this scope.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error if the store fails, if the scope is a guest and the feature doesn’t run for guests, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if called outside an application context.

<a id="method.activate_with"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#961)

#### `pub async fn activate_with<F, T>( &self, feature: F, value: T, ) -> Result<(), Error>`

where F: \_\_For\<S\> + \_\_ActivateWith\<T\>,

Store `Some(value)` for this scope.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns the same errors as [`activate`](#method.activate "method laravel::feature::Features::activate"), or an error if the value doesn’t serialize.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if called outside an application context.

<a id="method.deactivate"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#978)

#### `pub async fn deactivate<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_For\<S\>,

Store the inactive value, `false` or `None`, for this scope.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns the same errors as [`activate`](#method.activate "method laravel::feature::Features::activate").

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics if called outside an application context.

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#991)

#### `pub async fn forget<F>(&self, feature: F) -> Result<(), Error>`

where F: \_\_For\<S\>,

Delete this scope’s stored value, so the next check resolves it again.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns the same errors as [`activate`](#method.activate "method laravel::feature::Features::activate").

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics if called outside an application context.

<a id="method.all"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1020)

#### `pub async fn all(&self) -> Result<Map<String, Value>, Error>`

The value of every feature of this scope’s type as JSON, keyed by stored name.

Inactive values are `false`, and one store query reads all the stored values. You may share the map with pages, such as through Inertia’s shared props. To share a user’s features with templates, use [`ShareFeatures`](struct.ShareFeatures.md "struct laravel::feature::ShareFeatures").

``` rust
use laravel::feature::HasFeatures;

let features = user.features().all().await?;

let new_api = features["new_api"] == true;
```

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns the same errors as [`active`](#method.active "method laravel::feature::Features::active"), for any of the features.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics if called outside an application context.

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#1049)

#### `pub async fn find(&self, name: &str) -> Result<Option<AnyFlag>, Error>`

Find the flag with this stored name.

The flag is one the application defines, as [`find`](fn.find.md "fn laravel::feature::find") returns it, or an external flag that the [store](trait.FeatureStore.md#method.defined_for "method laravel::feature::FeatureStore::defined_for") defines for this scope, such as a feature flag service’s flag. Returns `None` if neither defines it.

``` rust
use laravel::feature::HasFeatures;

if let Some(flag) = user.features().find("new-onboarding").await? {
    let active = user.features().active(flag).await?;
}
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error if the store fails.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics if called outside an application context.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#900)

### impl\<'a, S\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Features](struct.Features.md)\<'a, S\>

where S: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#900)

#### `fn clone(&self) -> Features<'a, S>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#900)

### impl\<'a, S\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Features](struct.Features.md)\<'a, S\>

where S: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#900)

### impl\<'a, S\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Features](struct.Features.md)\<'a, S\>

where S: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#900)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
