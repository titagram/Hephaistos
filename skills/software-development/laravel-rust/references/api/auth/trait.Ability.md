> Laravel Rust 0.1.4 · `laravel::auth::Ability` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.Ability.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#158)

[laravel](../index.md)::[auth](index.md)

# Trait Ability 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#158)

``` rust
pub trait Ability<U, Args, M>:
    Copy
    + Send
    + Sync {
    // Required method
    fn check(
        self,
        user: Option<&U>,
        args: Args,
    ) -> impl Future<Output = Result<Access, Error>> + Send;
}
```

A policy method that [`can`](trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") and [`authorize`](trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") check for a `U`, with the method’s other arguments as `Args`.

Laravel implements `Ability` for every function whose first parameter is `&U` or `Option<&U>`, that takes up to three more parameters, and that returns a [`Decision`](trait.Decision.md "trait laravel::auth::Decision") or a `Send` future of one. `Args` is `()` when there are no more parameters, the argument itself when there is one, and a tuple when there are two or three. `M` only tells the implementations apart, so you never name it.

A method that takes `&U` denies a guest without running. A method that takes `Option<&U>` also runs for guests, with `None`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.check"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#160)

#### `fn check( self, user: Option<&U>, args: Args, ) -> impl Future<Output = Result<Access, Error>> + Send`

Runs the method for this user, or for a guest when `user` is `None`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
