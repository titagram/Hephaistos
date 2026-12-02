> Laravel Rust 0.1.4 · `laravel::config::Section` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/struct.Section.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#45)

[laravel](../index.md)::[config](index.md)

# Struct Section 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#45)

``` rust
pub struct Section<T>(/* private fields */);
```

A config section, taken as a handler argument.

`T` may be one of the application’s own sections or one of the framework’s, such as [`App`](app/struct.App.md "struct laravel::config::app::App"). `Section<T>` dereferences to `T`. Service factories, `#[inject]` fields, jobs, listeners, and scheduled callbacks may take a `Section<T>` too.

``` rust
use laravel::config::Section;

pub struct Services {
    pub stripe_key: String,
}

async fn checkout(services: Section<Services>) -> String {
    format!("Charging with {}", services.stripe_key)
}
```

If the section isn’t [set](struct.Config.md#method.set "method laravel::config::Config::set"), the request fails with a `500` server error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Section%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#55)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Section](struct.Section.md)\<T\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#56)

#### `fn clone(&self) -> Section<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Section%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#61)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Section](struct.Section.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#62)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Section%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#47)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Section](struct.Section.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#48)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#50)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-FromRequestParts%3CS%3E-for-Section%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#67)

### impl\<S, T\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Section](struct.Section.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#72)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/section.rs#74)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Section<T>, <Section<T> as FromRequestParts<S>>::Rejection>`

Perform the extraction.
