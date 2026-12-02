> Laravel Rust 0.1.4 · `laravel::container::Callback` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/trait.Callback.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#28)

[laravel](../index.md)::[container](index.md)

# Trait Callback 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#28)

``` rust
pub trait Callback<Args>:
    Send
    + Sync
    + 'static {
    type Output;

    // Required method
    fn call(&self) -> impl Future<Output = Result<Self::Output, Error>> + Send;
}
```

An async function or closure whose arguments the container resolves when it’s called.

`Callback` is implemented for functions and reusable closures that take up to sixteen arguments, each an `Inject<T>` service or a `Section<T>` config section. Scheduled tasks, their hooks, and [ticks](../task/struct.Ticks.md "struct laravel::task::Ticks") take callbacks.

``` rust
use laravel::container::Inject;

async fn send_digest(digests: Inject<Digests>) -> laravel::Result<()> {
    Ok(())
}

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(send_digest).daily();
});
```

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#30)

#### `type Output`

The callback’s return value.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.call"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#42)

#### `fn call(&self) -> impl Future<Output = Result<Self::Output, Error>> + Send`

Resolves the callback’s arguments in the current context, then calls it.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when one of the callback’s services can’t be resolved, as [`resolve`](../fn.resolve.md "fn laravel::resolve") fails, or when one of its config sections isn’t set.

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside the application when the callback takes arguments.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#143)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable, A14: \_\_Injectable, A15: \_\_Injectable, A16: \_\_Injectable,

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#143)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#142)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable, A14: \_\_Injectable, A15: \_\_Injectable,

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#142)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#141)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable, A14: \_\_Injectable,

<a id="associatedtype.Output-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#141)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#140)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable,

<a id="associatedtype.Output-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#140)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#139)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable,

<a id="associatedtype.Output-5"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#139)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#138)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable,

<a id="associatedtype.Output-6"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#138)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#137)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable,

<a id="associatedtype.Output-7"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#137)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#136)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable,

<a id="associatedtype.Output-8"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#136)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#135)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7, A8\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7, A8) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable,

<a id="associatedtype.Output-9"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#135)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#134)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6, A7\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6, A7)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6, A7) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable,

<a id="associatedtype.Output-10"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#134)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#133)

### impl\<H, F, R, A1, A2, A3, A4, A5, A6\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5, A6)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5, A6) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable,

<a id="associatedtype.Output-11"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#133)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#132)

### impl\<H, F, R, A1, A2, A3, A4, A5\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4, A5)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4, A5) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable,

<a id="associatedtype.Output-12"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#132)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#131)

### impl\<H, F, R, A1, A2, A3, A4\> [Callback](trait.Callback.md)\<[(A1, A2, A3, A4)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3, A4) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable,

<a id="associatedtype.Output-13"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#131)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#130)

### impl\<H, F, R, A1, A2, A3\> [Callback](trait.Callback.md)\<[(A1, A2, A3)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2, A3) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable,

<a id="associatedtype.Output-14"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#130)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#129)

### impl\<H, F, R, A1, A2\> [Callback](trait.Callback.md)\<[(A1, A2)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1, A2) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable, A2: \_\_Injectable,

<a id="associatedtype.Output-15"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#129)

#### `type Output = R`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#128)

### impl\<H, F, R, A1\> [Callback](trait.Callback.md)\<[(A1,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)(A1) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), A1: \_\_Injectable,

<a id="associatedtype.Output-16"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#128)

#### `type Output = R`

<a id="impl-Callback%3C()%3E-for-H"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#127)

### impl\<H, F, R\> [Callback](trait.Callback.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\> for H

where H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)() -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

<a id="associatedtype.Output-17"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/callback.rs#127)

#### `type Output = R`
