> Laravel Rust 0.1.4 · `laravel::inertia::Adapter` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/struct.Adapter.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#677)

[laravel](../index.md)::[inertia](index.md)

# Struct Adapter 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#677)

``` rust
pub struct Adapter<M>(/* private fields */);
```

An Inertia [`Middleware`](trait.Middleware.md "trait laravel::inertia::Middleware") adapted into group middleware. Create one with [`middleware()`](fn.middleware.md "fn laravel::inertia::middleware").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Adapter%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#676)

### impl\<M\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Adapter](struct.Adapter.md)\<M\>

where M: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#676)

#### `fn clone(&self) -> Adapter<M>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Adapter%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#676)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Adapter](struct.Adapter.md)\<M\>

where M: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#676)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoMiddleware-for-Adapter%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#679)

### impl\<M\> [IntoMiddleware](../http/trait.IntoMiddleware.md) for [Adapter](struct.Adapter.md)\<M\>

where M: [Middleware](trait.Middleware.md),

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#680)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.
