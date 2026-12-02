> Laravel Rust 0.1.4 · `laravel::prelude::Inject` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Inject.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#271)

[laravel](../index.md)::[prelude](index.md)

# Struct Inject 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#271)

``` rust
pub struct Inject<T>(/* private fields */)
where
    T: ?Sized;
```

A service from the container, as a handler or middleware argument.

`Inject<T>` dereferences to `T`.

``` rust
use laravel::container::Inject;

pub struct Stripe { key: String }
impl Stripe { async fn charge(&self, cents: u64) {} }

async fn checkout(stripe: Inject<Stripe>) -> &'static str {
    stripe.charge(2_000).await;

    "Paid"
}
```

`T` may be a trait object, such as `Inject<dyn CacheStore>`, registered with \[`Registrar::instance_as`\], \[`Registrar::singleton_as`\], or \[`Registrar::bind_as`\]. Cloning an `Inject` shares the same service and doesn’t require `T: Clone`.

If no service is registered as `T`, or building the service fails, the request fails with a server error, and the framework reports the error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Inject%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#281)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Inject](../container/struct.Inject.md)\<T\>

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#282)

#### `fn clone(&self) -> Inject<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Inject%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#324)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Inject](../container/struct.Inject.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#325)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Inject%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#273)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Inject](../container/struct.Inject.md)\<T\>

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#274)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#276)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-From%3CArc%3CT%3E%3E-for-Inject%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#318)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<T\>\> for [Inject](../container/struct.Inject.md)\<T\>

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Wraps a shared handle as an injection, such as to call a service function or a handler yourself in a test.

``` rust
use std::sync::Arc;
use laravel::container::Inject;

pub struct Stripe;

let stripe: Inject<Stripe> = Arc::new(Stripe).into();
```

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#319)

#### `fn from(service: Arc<T>) -> Inject<T>`

Converts to this type from the input type.

<a id="impl-From%3CInject%3CT%3E%3E-for-Arc%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#301)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Inject](../container/struct.Inject.md)\<T\>\> for [Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<T\>

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Converts the injection into the shared handle, to keep the service in another value’s `Arc<T>` field.

``` rust
use std::sync::Arc;
use laravel::container::Inject;

pub struct Stripe;
pub struct Checkout { stripe: Arc<Stripe> }

async fn checkout(stripe: Inject<Stripe>) {
    let checkout = Checkout { stripe: stripe.into() };
}
```

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#302)

#### `fn from(service: Inject<T>) -> Arc<T> ⓘ`

Converts to this type from the input type.

<a id="impl-FromRequestParts%3CS%3E-for-Inject%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#335)

### impl\<S, T\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Inject](../container/struct.Inject.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#340)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#342)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Inject<T>, Error>`

Perform the extraction.
