> Laravel Rust 0.1.4 · `laravel::feature::flag` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/attr.flag.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#37)

[laravel](../index.md)::[feature](index.md)

# Attribute Macro flag 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#37)

``` rust
#[flag]
```

Make a function a feature flag.

The function decides the feature’s first value for a scope. The attribute turns it into a unit struct of the same name, which the [`feature`](index.md "mod laravel::feature") functions take:

``` rust
use laravel::feature::flag;
use laravel::lottery::Lottery;

#[derive(Clone, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum ButtonColor { BlueSapphire, SeafoamGreen, TartOrange }

#[flag]
pub async fn new_api(user: &User) -> bool {
    user.is_staff || Lottery::odds(1, 100).draw()
}

#[flag(name = "purchase-button")]
pub fn purchase_button(_user: &User) -> Option<ButtonColor> {
    Some(ButtonColor::SeafoamGreen)
}

#[flag(before = new_checkout_paused)]
pub fn new_checkout(_user: &User) -> bool {
    true
}

fn new_checkout_paused(user: &User) -> Option<bool> {
    laravel::config().section::<Flags>().checkout_paused.then_some(user.is_staff)
}

#[flag]
pub fn holiday_banner(user: Option<&User>) -> bool {
    user.is_none()
}

#[flag(before = maintenance_from_config)]
pub fn maintenance_banner() -> bool {
    false
}

fn maintenance_from_config() -> Option<bool> {
    laravel::config().section::<Flags>().maintenance.then_some(true)
}
```

The first parameter decides the feature’s scope:

- `&User` checks the feature for a user. The feature is inactive for guests, and neither the function nor its `before` hook runs for them.
- `Option<&User>` also runs for guests, with `None`, and every guest shares one value.
- Without a scope parameter, the feature has one value for the whole application.

The other parameters are [`Inject<T>`](../container/struct.Inject.md "struct laravel::container::Inject") services and [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections, in any order. Laravel resolves them only when the function runs. A check that finds a stored value doesn’t resolve them, and a stored value doesn’t change when the config changes.

The function returns `bool`, or `Option<T>` for a rich value, where `None` means inactive. It may also return a `laravel::Result` of either, and it may be async. The store keeps rich values as JSON, so `T` must implement `Serialize`, `Deserialize`, and `Clone`.

`name = ".."` sets the stored name, which defaults to the function’s name. Keep the name stable, because renaming it orphans every stored value. The application fails to boot when two features share a name.

`before = function` names a hook that runs on every check, before Laravel reads the stored value. The hook takes the feature’s scope parameter, or no parameters for an application-wide feature, and returns an `Option` of the feature’s value. `Some` takes priority over the stored value without replacing it, and `None` lets the stored value decide. To follow config on every check, read the config in the hook, as `maintenance_from_config` does.

A feature checks one scope type, so checking it for another type doesn’t compile:

[ⓘ](attr.flag.md)

``` rust
use laravel::feature::{flag, HasFeatures, ScopeKey};

pub struct User;
pub struct Team;

#[flag]
pub fn new_api(_user: &User) -> bool { true }

async fn check(team: Team) -> laravel::Result<bool> {
    team.features().active(new_api).await
}
```

A rich feature activates with a value, so [`activate`](fn.activate.md "fn laravel::feature::activate") doesn’t take one:

[ⓘ](attr.flag.md)

``` rust
use laravel::feature::{self, flag};

#[flag]
pub fn greeting() -> Option<String> { None }

async fn launch() -> laravel::Result<()> {
    feature::activate(greeting).await
}
```

Only the scope is borrowed. A parameter after the scope that isn’t `Inject<T>` or `Section<T>` doesn’t compile:

[ⓘ](attr.flag.md)

``` rust
pub struct Plans;

#[laravel::feature::flag]
pub fn new_api(_user: &User, _plans: Plans) -> bool { true }
```
