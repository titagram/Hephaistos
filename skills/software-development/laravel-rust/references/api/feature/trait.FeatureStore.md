> Laravel Rust 0.1.4 · `laravel::feature::FeatureStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/trait.FeatureStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#94)

[laravel](../index.md)::[feature](index.md)

# Trait FeatureStore 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#94)

``` rust
pub trait FeatureStore:
    Send
    + Sync
    + 'static {
    // Required methods
    fn get_many(
        &self,
        features: &[&str],
        scopes: &[ScopeKey],
    ) -> impl Future<Output = Result<HashMap<(String, ScopeKey), String>, Error>> + Send;
    fn add(
        &self,
        feature: &str,
        scope: &ScopeKey,
        value: &str,
    ) -> impl Future<Output = Result<Option<String>, Error>> + Send;
    fn set(
        &self,
        feature: &str,
        scope: &ScopeKey,
        value: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn update_all(
        &self,
        feature: &str,
        value: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn forget(
        &self,
        feature: &str,
        scope: &ScopeKey,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn purge(
        &self,
        features: &[&str],
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn stored_names(
        &self,
    ) -> impl Future<Output = Result<Vec<String>, Error>> + Send;

    // Provided method
    fn defined_for(
        &self,
        scope: &ScopeKey,
    ) -> impl Future<Output = Result<Vec<String>, Error>> + Send { ... }
}
```

A store that keeps feature values, for a driver registered through [`Drivers`](struct.Drivers.md "struct laravel::feature::Drivers").

Each value is a feature’s JSON, as text, for one scope. The built-in `memory` and `database` stores also implement this trait.

``` rust
use std::sync::Mutex;

use laravel::feature::{FeatureStore, ScopeKey, StoredValues};

#[derive(Default)]
pub struct LocalStore(Mutex<StoredValues>);

impl FeatureStore for LocalStore {
    async fn get_many(&self, features: &[&str], scopes: &[ScopeKey]) -> laravel::Result<StoredValues> {
        let rows = self.0.lock().unwrap();
        let mut found = StoredValues::new();

        for feature in features {
            for scope in scopes {
                let key = ((*feature).to_owned(), scope.clone());
                if let Some(value) = rows.get(&key) {
                    found.insert(key, value.clone());
                }
            }
        }

        Ok(found)
    }

    async fn add(&self, feature: &str, scope: &ScopeKey, value: &str) -> laravel::Result<Option<String>> {
        let mut rows = self.0.lock().unwrap();
        let key = (feature.to_owned(), scope.clone());

        if let Some(earlier) = rows.get(&key) {
            return Ok(Some(earlier.clone()));
        }

        rows.insert(key, value.to_owned());

        Ok(None)
    }

    async fn set(&self, feature: &str, scope: &ScopeKey, value: &str) -> laravel::Result<()> {
        self.0.lock().unwrap().insert((feature.to_owned(), scope.clone()), value.to_owned());
        Ok(())
    }

    async fn update_all(&self, feature: &str, value: &str) -> laravel::Result<()> {
        for ((name, _), stored) in self.0.lock().unwrap().iter_mut() {
            if name == feature {
                value.clone_into(stored);
            }
        }

        Ok(())
    }

    async fn forget(&self, feature: &str, scope: &ScopeKey) -> laravel::Result<()> {
        self.0.lock().unwrap().remove(&(feature.to_owned(), scope.clone()));
        Ok(())
    }

    async fn purge(&self, features: &[&str]) -> laravel::Result<()> {
        self.0.lock().unwrap().retain(|(name, _), _| !features.contains(&name.as_str()));
        Ok(())
    }

    async fn stored_names(&self) -> laravel::Result<Vec<String>> {
        Ok(self.0.lock().unwrap().keys().map(|(name, _)| name.clone()).collect())
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.get_many"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#108)

#### `fn get_many( &self, features: &[&str], scopes: &[ScopeKey], ) -> impl Future<Output = Result<HashMap<(String, ScopeKey), String>, Error>> + Send`

Return the stored values of these features for these scopes, in one read.

Leave out the pairs without a value. A single check reads one feature for one scope. [`Features::all`](struct.Features.md#method.all "method laravel::feature::Features::all") and [`ShareFeatures`](struct.ShareFeatures.md "struct laravel::feature::ShareFeatures") read every feature of a scope type, and [`load`](fn.load.md "fn laravel::feature::load") reads one feature for many scopes, so a request makes one read instead of one for each pair.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the store can’t be read. A missing value isn’t an error.

<a id="tymethod.add"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#121)

#### `fn add( &self, feature: &str, scope: &ScopeKey, value: &str, ) -> impl Future<Output = Result<Option<String>, Error>> + Send`

Store the value atomically unless the scope already has one.

Return the value the scope had, or `None` if the store kept this value. When two requests check a feature for the same scope for the first time at once, both call `add`, and both use the value that the first one stored. Insert and read in one operation, such as an insert that ignores conflicts on a unique key, so a value stored between the two steps isn’t lost.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error if the store can’t be written.

<a id="tymethod.set"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#128)

#### `fn set( &self, feature: &str, scope: &ScopeKey, value: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Store the value, replacing any value the scope had.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error if the store can’t be written.

<a id="tymethod.update_all"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#135)

#### `fn update_all( &self, feature: &str, value: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Replace the value of every scope that has one. Leave scopes without a value as they are.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error if the store can’t be written.

<a id="tymethod.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#142)

#### `fn forget( &self, feature: &str, scope: &ScopeKey, ) -> impl Future<Output = Result<(), Error>> + Send`

Delete the scope’s value, if it has one.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error if the store can’t be written.

<a id="tymethod.purge"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#149)

#### `fn purge( &self, features: &[&str], ) -> impl Future<Output = Result<(), Error>> + Send`

Delete every value of these features, for every scope. `features` is never empty.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error if the store can’t be written.

<a id="tymethod.stored_names"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#156)

#### `fn stored_names( &self, ) -> impl Future<Output = Result<Vec<String>, Error>> + Send`

Return the names of the features with a stored value, in any order. Names may repeat.

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error if the store can’t be read.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.defined_for"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/store.rs#173)

#### `fn defined_for( &self, scope: &ScopeKey, ) -> impl Future<Output = Result<Vec<String>, Error>> + Send`

Return the names of flags that this store defines for the scope and the application’s code doesn’t, such as the flags of a feature flag service.

[`Features::find`](struct.Features.md#method.find "method laravel::feature::Features::find") finds these flags, and [`Features::all`](struct.Features.md#method.all "method laravel::feature::Features::all") and [`ShareFeatures`](struct.ShareFeatures.md "struct laravel::feature::ShareFeatures") list them. Their values come from [`get_many`](#tymethod.get_many "method laravel::feature::FeatureStore::get_many"), and a missing value is inactive. Because the application never decides their values, Laravel never calls [`add`](#tymethod.add "method laravel::feature::FeatureStore::add") for them. By default, a store defines no external flags.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error if the store can’t be read.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
