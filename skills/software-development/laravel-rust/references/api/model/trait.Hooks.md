> Laravel Rust 0.1.4 · `laravel::model::Hooks` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Hooks.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#59)

[laravel](../index.md)::[model](index.md)

# Trait Hooks 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#59)

``` rust
pub trait Hooks:
    Sized
    + Send
    + Sync
    + 'static {
    // Provided methods
    fn creating(
        _draft: &mut Draft<Self>,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn updating(
        &mut self,
        _changes: &Changes<Self>,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn deleting(&self) -> impl Future<Output = Result<(), Error>> + Send { ... }
}
```

Code that runs before a model’s writes.

Every method has a default that does nothing. `#[model]` implements the trait with those defaults, unless you declare the model with `#[model(hooks)]` and implement `Hooks` yourself:

``` rust
use laravel::model::{Changes, Draft, Hooks, model};
use laravel::str::Str;

#[model(hooks)]
pub struct Post {
    pub id: i64,
    pub title: String,
    pub slug: String,
    pub locked: bool,
}

impl Hooks for Post {
    async fn creating(post: &mut Draft<Self>) -> laravel::Result<()> {
        if let Some(slug) = post.get(Post::title).map(|title| title.slug()) {
            post.set(Post::slug, slug);
        }

        Ok(())
    }

    async fn updating(&mut self, changes: &Changes<Self>) -> laravel::Result<()> {
        if changes.has(Post::title) {
            self.slug = self.title.slug();
        }

        Ok(())
    }

    async fn deleting(&self) -> laravel::Result<()> {
        laravel::abort_if(self.locked, 409)
    }
}
```

An `Err` from `creating`, `updating`, or `deleting` stops the write, and the caller gets the error. Hooks run for writes of one model: creates, updates, `delete`, and `destroy`. Writes through a query, such as `User::query().filter(..).delete()`, `insert`, and `upsert`, run no hooks.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.creating"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#70)

#### `fn creating( _draft: &mut Draft<Self>, ) -> impl Future<Output = Result<(), Error>> + Send`

Runs before a create inserts a row, with the columns the create is about to insert.

Change the columns with [`Draft::set`](struct.Draft.md#method.set "method laravel::model::Draft::set").

The draft leaves out the timestamps, and the key when the database assigns it or [`ModelKey`](trait.ModelKey.md "trait laravel::model::ModelKey") generates it.

<a id="errors"></a>

##### [§](#errors)Errors

An error stops the insert, and the create returns it.

<a id="method.updating"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#83)

#### `fn updating( &mut self, _changes: &Changes<Self>, ) -> impl Future<Output = Result<(), Error>> + Send`

Runs before an update writes, with the changed model and the columns that changed.

The update also writes the changes that the hook makes to `self`. When the hook undoes every change, the update writes nothing.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

An error stops the write and returns to the caller. The model keeps the values it had before the update.

<a id="method.deleting"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/lifecycle.rs#93)

#### `fn deleting(&self) -> impl Future<Output = Result<(), Error>> + Send`

Runs before `delete` or `destroy` deletes the model’s row.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

An error stops the delete, and `delete` or `destroy` returns it. `destroy` keeps the rows it deleted before the error.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
