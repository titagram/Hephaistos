> Laravel Rust 0.1.4 · `laravel::prelude::HasFeatures` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.HasFeatures.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#451)

[laravel](../index.md)::[prelude](index.md)

# Trait HasFeatures 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#451)

``` rust
pub trait HasFeatures:
    Sized
    + Send
    + Sync
    + 'static {
    // Required method
    fn feature_key(&self) -> ScopeKey;

    // Provided method
    fn features(&self) -> Features<'_, Self> { ... }
}
```

A type that features are checked for, such as a user or a team.

Check and change a scope’s features through [`features`](../feature/trait.HasFeatures.md#method.features "method laravel::feature::HasFeatures::features"). Every [`Authenticatable`](../auth/trait.Authenticatable.md "trait laravel::auth::Authenticatable") user has features, keyed by the type’s name and the user’s ID, as `User|42`. Implement this trait for other scopes:

``` rust
use laravel::feature::{HasFeatures, ScopeKey};

pub struct Team {
    pub id: i64,
}

impl HasFeatures for Team {
    fn feature_key(&self) -> ScopeKey {
        ScopeKey::new("Team", self.id)
    }
}
```

[`Global`](../feature/struct.Global.md "struct laravel::feature::Global") is the scope of application-wide features. The prelude imports this trait, so `features` is available without an import.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.feature_key"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#456)

#### `fn feature_key(&self) -> ScopeKey`

The key the store keeps this scope’s values under.

Keep the key stable across deploys, because changing it orphans every stored value of the type.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.features"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#473)

#### `fn features(&self) -> Features<'_, Self>`

Check and change features for this scope.

``` rust
if team.features().active(billing_v2).await? {
    // ...
}
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-HasFeatures-for-Global"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#546)

### `impl HasFeatures for Global`

<a id="impl-HasFeatures-for-U"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#512)

### impl\<U\> [HasFeatures](../feature/trait.HasFeatures.md) for U

where U: [Authenticatable](../auth/trait.Authenticatable.md),

A user’s key is its type’s name and ID, as `User|42`.
