> Laravel Rust 0.1.4 · `laravel::routing::RouteHandler` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/trait.RouteHandler.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#14)

[laravel](../index.md)::[routing](index.md)

# Trait RouteHandler 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#14)

``` rust
pub trait RouteHandler<T>: 'static { }
```

A function that identifies the routes it handles, such as `users::show`, so you can link to those routes with [`url::route`](../url/fn.route.md "fn laravel::url::route").

Every function and closure with up to sixteen arguments implements this trait. Unlike [`Handler`](trait.Handler.md "trait laravel::routing::Handler"), it doesn’t check the arguments or the return type, so a handler can link to its own route, such as to the route’s next page.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#38)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15, A16) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#37)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, A15) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#36)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#35)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#34)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#33)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#32)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9, A10) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#31)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8, A9\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8, A9)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8, A9) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#30)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7, A8\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7, A8)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7, A8) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#29)

### impl\<F, R, A1, A2, A3, A4, A5, A6, A7\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6, A7)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6, A7) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#28)

### impl\<F, R, A1, A2, A3, A4, A5, A6\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5, A6)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5, A6) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#27)

### impl\<F, R, A1, A2, A3, A4, A5\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4, A5)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4, A5) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#26)

### impl\<F, R, A1, A2, A3, A4\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3, A4)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3, A4) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#25)

### impl\<F, R, A1, A2, A3\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2, A3)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2, A3) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#24)

### impl\<F, R, A1, A2\> [RouteHandler](trait.RouteHandler.md)\<[(A1, A2)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1, A2) -\> R + 'static,

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#23)

### impl\<F, R, A1\> [RouteHandler](trait.RouteHandler.md)\<[(A1,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)(A1) -\> R + 'static,

<a id="impl-RouteHandler%3C()%3E-for-F"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/handler.rs#22)

### impl\<F, R\> [RouteHandler](trait.RouteHandler.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\> for F

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> R + 'static,
