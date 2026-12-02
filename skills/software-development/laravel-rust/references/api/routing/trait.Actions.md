> Laravel Rust 0.1.4 · `laravel::routing::Actions` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/trait.Actions.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#69)

[laravel](../index.md)::[routing](index.md)

# Trait Actions 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#69)

``` rust
pub trait Actions {
    // Required method
    fn into_actions(self) -> Vec<Action>;
}
```

One action or several actions, for the [`ResourceRoutes`](struct.ResourceRoutes.md "struct laravel::routing::ResourceRoutes") methods that take actions, such as `Action::Show` or `[Action::Show, Action::Update]`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_actions"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#71)

#### `fn into_actions(self) -> Vec<Action>`

The actions, in the order given.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Actions-for-%26%5BAction%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#86)

### `impl Actions for &[Action]`

<a id="method.into_actions"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#87)

#### `fn into_actions(self) -> Vec<Action>`

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#80)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Actions](trait.Actions.md) for \[[Action](enum.Action.md); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_actions-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#81)

#### `fn into_actions(self) -> Vec<Action>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Actions-for-Action"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#74)

### `impl Actions for Action`
