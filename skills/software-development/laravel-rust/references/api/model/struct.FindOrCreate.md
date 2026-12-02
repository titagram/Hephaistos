> Laravel Rust 0.1.4 · `laravel::model::FindOrCreate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.FindOrCreate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#607)

[laravel](../index.md)::[model](index.md)

# Struct FindOrCreate 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#607)

``` rust
pub struct FindOrCreate<M>(/* private fields */);
```

A pending `first_or_create` or `update_or_create` call on a model.

Await it to get the model, or call [`found_or_created`](#method.found_or_created "method laravel::model::FindOrCreate::found_or_created") to also learn whether the call inserted the row.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FindOrCreate%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#609)

### impl\<M\> [FindOrCreate](struct.FindOrCreate.md)\<M\>

<a id="method.found_or_created"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#637)

#### `pub fn found_or_created( self, ) -> Pin<Box<dyn Future<Output = Result<FoundOrCreated<M>, Error>> + Send>>`

Returns the model with whether the call inserted its row.

The result is [`FoundOrCreated::Created`](enum.FoundOrCreated.md#variant.Created "variant laravel::model::FoundOrCreated::Created") when the call inserted the row, or [`FoundOrCreated::Found`](enum.FoundOrCreated.md#variant.Found "variant laravel::model::FoundOrCreated::Found") when the row already existed. `update_or_create` updates a row that it found.

``` rust
use laravel::model::FoundOrCreated;

let user = User::update_or_create(User::github_id.eq(github_id), create!(User { name, .. }))
    .found_or_created()
    .await?;

if let FoundOrCreated::Created(user) = &user {
    println!("Welcome, {}!", user.name);
}

let user = user.into_model();
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns the same errors as awaiting the find-or-create.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-FindOrCreate%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#651)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [FindOrCreate](struct.FindOrCreate.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#652)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-FindOrCreate%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#642)

### impl\<M\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [FindOrCreate](struct.FindOrCreate.md)\<M\>

where M: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#643)

#### `type Output = Result<M, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#644)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<M, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#646)

#### `fn into_future(self) -> <FindOrCreate<M> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
