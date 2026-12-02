> Laravel Rust 0.1.4 · `laravel::model::Created` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Created.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#376)

[laravel](../index.md)::[model](index.md)

# Struct Created 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#376)

``` rust
pub struct Created<M> {
    pub model: M,
}
```

The event that a create dispatches after inserting a model.

``` rust
use laravel::event::{Event, listener};
use laravel::model::Created;

#[listener]
async fn send_welcome(event: Event<Created<User>>) -> laravel::Result<()> {
    let address = &event.model.email;

    // Send the welcome email...

    Ok(())
}
```

<a id="fields"></a>

## Fields

<a id="structfield.model"></a>

[§](#structfield.model)`model: M`

The model, as the database stored it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Created%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#375)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Created](struct.Created.md)\<M\>

where M: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#375)

#### `fn clone(&self) -> Created<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Created%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#375)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Created](struct.Created.md)\<M\>

where M: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#375)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Queueable-for-Created%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/models.rs#118)

### impl\<M\> [Queueable](../queue/trait.Queueable.md) for [Created](struct.Created.md)\<M\>

where M: [Model](trait.Model.md),

Stored as `{"model": 42}`, and restored by reading the row again.
