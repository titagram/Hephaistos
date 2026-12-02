> Laravel Rust 0.1.4 · `laravel::feature` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/feature/mod.rs#1)

[laravel](../index.md)

# Module feature 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/feature/mod.rs#1)

Feature flags let you ship code before everyone sees it, such as a new API that staff get first, then one customer in a hundred.

A feature is a function marked [`#[flag]`](attr.flag.md "attr laravel::feature::flag"). It decides the feature’s first value for a scope, such as a user, a team, or the whole application. The store keeps that value, so later checks read it back instead of running the function again:

``` rust
use laravel::auth::Authenticated;
use laravel::feature::flag;
use laravel::lottery::Lottery;
use laravel::prelude::*;

/// Staff get the new API, then one customer in a hundred.
#[flag]
pub fn new_api(user: &User) -> bool {
    user.is_staff || Lottery::odds(1, 100).draw()
}

async fn servers(Authenticated(user): Authenticated<User>) -> laravel::Result<&'static str> {
    Ok(if user.features().active(new_api).await? { "new" } else { "legacy" })
}
```

Every [`Authenticatable`](../auth/trait.Authenticatable.md "trait laravel::auth::Authenticatable") user has features through [`HasFeatures`](trait.HasFeatures.md "trait laravel::prelude::HasFeatures"), and other scopes, such as teams, implement it. The free functions, such as [`active`](fn.active.md "fn laravel::feature::active"), check application-wide features, and [`guest`](fn.guest.md "fn laravel::feature::guest") checks features for a visitor who isn’t logged in. [`RequireFeature`](struct.RequireFeature.md "struct laravel::feature::RequireFeature") guards a route, and [`ShareFeatures`](struct.ShareFeatures.md "struct laravel::feature::ShareFeatures") shares a user’s features with templates. In tests, [`fake()`](fn.fake.md "fn laravel::feature::fake") and [`fake_using`](fn.fake_using.md "fn laravel::feature::fake_using") pin a feature’s value.

The store files a user’s values under the type’s name and the user’s ID, as `User|42`, so renaming the user type loses its stored values. Within one request, command, or [`Application::scope`](../foundation/struct.Application.md#method.scope "method laravel::foundation::Application::scope"), every check of a feature for one scope sees the same value: the first check reads the store, and later checks reuse it. When two requests check a feature for the same scope for the first time at once, both run the function, and both use the value the first one stored.

The `database` store’s table must exist before the first check, which otherwise fails with the database’s error. When `FEATURE_STORE` names a store no one registered, the application doesn’t boot.

[`ShareFeatures`](struct.ShareFeatures.md "struct laravel::feature::ShareFeatures") checks every feature of the user’s type on each request. In an HTTP test, those checks may take the results of [`Lottery::fix`](../lottery/struct.Lottery.md#method.fix "associated function laravel::lottery::Lottery::fix") before the feature you’re testing, so prefer [`fake()`](fn.fake.md "fn laravel::feature::fake") when one feature’s value matters.

The [feature flags guide](../../manual/feature-flags.md) covers setup, the features table, and rollouts.

<a id="macros"></a>

## Macros

[table](macro.table.md)  
Define a migration’s `migrate` function to create the `database` feature store’s table.

<a id="structs"></a>

## Structs

[AnyFlag](struct.AnyFlag.md)  
A flag found by its stored name while the application runs.

[Drivers](struct.Drivers.md)  
The registry of feature store drivers, from [`Registrar::features`](../container/struct.Registrar.md#method.features).

[Everyone](struct.Everyone.md)  
Changes to a feature’s stored values for every scope, from [`everyone`](fn.everyone.md "fn laravel::feature::everyone").

[Features](struct.Features.md)  
The features of one scope, from [`HasFeatures::features`](trait.HasFeatures.md#method.features "method laravel::feature::HasFeatures::features"), or of a guest, from [`guest`](fn.guest.md "fn laravel::feature::guest").

[Global](struct.Global.md)  
The scope of application-wide features, whose function takes no scope.

[RequireFeature](struct.RequireFeature.md)  
Route middleware that responds with `400 Bad Request` unless the feature is active.

[ScopeKey](struct.ScopeKey.md)  
How the store identifies a scope, by its kind and ID, as `User|42`.

[ShareFeatures](struct.ShareFeatures.md)  
Middleware that shares the request’s user’s features with templates, for the `feature(name)` template function.

<a id="traits"></a>

## Traits

[Feature](trait.Feature.md)  
A feature flag, which [`#[flag]`](attr.flag.md "attr laravel::feature::flag") implements for the unit struct it makes from a function.

[FeatureStore](trait.FeatureStore.md)  
A store that keeps feature values, for a driver registered through [`Drivers`](struct.Drivers.md "struct laravel::feature::Drivers").

[HasFeatures](trait.HasFeatures.md)  
A type that features are checked for, such as a user or a team.

[OptionalFeatures](trait.OptionalFeatures.md)  
Check and change features on an `Option<S>` or `Option<&S>`, treating `None` as a guest.

[Value](trait.Value.md)  
A feature’s value, which is `bool`, or `Option<T>` for a rich value such as a button color.

<a id="functions"></a>

## Functions

[activate](fn.activate.md)  
Store `true` for the application-wide feature.

[activate_with](fn.activate_with.md)  
Store `Some(value)` for the application-wide feature.

[active](fn.active.md)  
Whether the application-wide feature is active, meaning its value is `true`, or `Some` for a rich value.

[all](fn.all.md)  
The value of every application-wide feature as JSON, keyed by stored name.

[deactivate](fn.deactivate.md)  
Store the inactive value, `false` or `None`, for the application-wide feature.

[defined](fn.defined.md)  
Every flag the application defines, sorted by stored name.

[everyone](fn.everyone.md)  
Change a feature’s stored values for every scope at once, as in `feature::everyone().forget(new_api)`.

[fake](fn.fake.md)  
Make every check of the feature return this value, for every scope, for the rest of the application’s life.

[fake_using](fn.fake_using.md)  
Make every check of the feature return what the closure returns, for the rest of the application’s life.

[find](fn.find.md)  
Find the flag with this stored name, or return `None` if the application doesn’t define one.

[forget](fn.forget.md)  
Delete the application-wide feature’s stored value, so the next check resolves it again.

[guest](fn.guest.md)  
Features of the scope type `S` for a visitor who isn’t logged in.

[load](fn.load.md)  
Read the feature’s values for many scopes with one store query, and resolve the missing ones.

[value](fn.value.md)  
The application-wide feature’s value, which is `bool`, or `Option<T>` for a rich value.

<a id="types"></a>

## Type Aliases

[StoredValues](type.StoredValues.md)  
Stored values, by feature name and scope.

<a id="attributes"></a>

## Attribute Macros

[flag](attr.flag.md)  
Make a function a feature flag.
