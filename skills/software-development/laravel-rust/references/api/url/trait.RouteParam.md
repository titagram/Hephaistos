> Laravel Rust 0.1.4 · `laravel::url::RouteParam` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/url/trait.RouteParam.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#121)

[laravel](../index.md)::[url](index.md)

# Trait RouteParam 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#121)

``` rust
pub trait RouteParam {
    // Required method
    fn to_route_param(&self) -> String;
}
```

A value that can fill a route parameter.

You may implement it for your own types, such as models, to pass them directly, as in `route(users::show, &user)`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.to_route_param"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#123)

#### `fn to_route_param(&self) -> String`

The value as it appears in the URL, before encoding.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-RouteParam-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for String`

<a id="method.to_route_param"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for i8`

<a id="method.to_route_param-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for i16`

<a id="method.to_route_param-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for i32`

<a id="method.to_route_param-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for i64`

<a id="method.to_route_param-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-i128"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for i128`

<a id="method.to_route_param-5"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-isize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for isize`

<a id="method.to_route_param-6"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for str`

<a id="method.to_route_param-7"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for u8`

<a id="method.to_route_param-8"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for u16`

<a id="method.to_route_param-9"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for u32`

<a id="method.to_route_param-10"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for u64`

<a id="method.to_route_param-11"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-u128"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for u128`

<a id="method.to_route_param-12"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-usize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

### `impl RouteParam for usize`

<a id="method.to_route_param-13"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#144)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#149)

### impl\<T\> [RouteParam](trait.RouteParam.md) for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [RouteParam](trait.RouteParam.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.to_route_param-14"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#150)

#### `fn to_route_param(&self) -> String`

<a id="impl-RouteParam-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#160)

### impl\<T\> [RouteParam](trait.RouteParam.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [RouteParam](trait.RouteParam.md),

`None` leaves out an optional parameter, as an empty value does.

<a id="method.to_route_param-15"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#161)

#### `fn to_route_param(&self) -> String`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-RouteParam-for-Ulid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#147)

### `impl RouteParam for Ulid`

<a id="impl-RouteParam-for-Uuid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/url.rs#147)

### `impl RouteParam for Uuid`
