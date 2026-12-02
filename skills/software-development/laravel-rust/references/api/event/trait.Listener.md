> Laravel Rust 0.1.4 · `laravel::event::Listener` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/trait.Listener.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#600)

[laravel](../index.md)::[event](index.md)

# Trait Listener 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#600)

``` rust
pub trait Listener<E, Args>:
    Send
    + Sync
    + 'static {
    // Required method
    fn call(
        &self,
        event: Event<E>,
    ) -> impl Future<Output = Result<(), Error>> + Send;
}
```

An async function or closure that takes an [`Event<E>`](struct.Event.md "struct laravel::event::Event") and injected services.

Laravel implements this trait for every supported listener signature, and the `Args` parameter lets Rust infer the argument types. Applications register listeners with [`Dispatcher::listen`](struct.Dispatcher.md#method.listen "method laravel::event::Dispatcher::listen").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.call"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#606)

#### `fn call( &self, event: Event<E>, ) -> impl Future<Output = Result<(), Error>> + Send`

Call the listener after resolving its service arguments in the current context.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when a service can’t be resolved, or returns the listener’s error.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#640)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable, A14: \_\_Injectable, A15: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#639)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable, A14: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#638)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable, A13: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#637)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable, A12: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#636)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable, A11: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#635)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable, A10: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#634)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8, A9)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8, A9) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable, A9: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#633)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7, A8\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7, A8)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7, A8) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable, A8: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#632)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6, A7\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6, A7)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6, A7) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable, A7: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#631)

### impl\<E, H, F, R, A1, A2, A3, A4, A5, A6\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5, A6)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5, A6) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable, A6: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#630)

### impl\<E, H, F, R, A1, A2, A3, A4, A5\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4, A5)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4, A5) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable, A5: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#629)

### impl\<E, H, F, R, A1, A2, A3, A4\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3, A4)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3, A4) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable, A4: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#628)

### impl\<E, H, F, R, A1, A2, A3\> [Listener](trait.Listener.md)\<E, [(A1, A2, A3)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2, A3) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable, A3: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#627)

### impl\<E, H, F, R, A1, A2\> [Listener](trait.Listener.md)\<E, [(A1, A2)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1, A2) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable, A2: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#626)

### impl\<E, H, F, R, A1\> [Listener](trait.Listener.md)\<E, [(A1,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>, A1) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md), A1: \_\_Injectable,

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#625)

### impl\<E, H, F, R\> [Listener](trait.Listener.md)\<E, [()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\> for H

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Event](struct.Event.md)\<E\>) -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), R: [CallbackResult](../container/trait.CallbackResult.md),
