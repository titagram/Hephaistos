> Laravel Rust 0.1.4 · `laravel::prelude::Authorizable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.Authorizable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#309)

[laravel](../index.md)::[prelude](index.md)

# Trait Authorizable 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#309)

``` rust
pub trait Authorizable: Sized + Sync {
    // Provided methods
    fn can<Args, M>(
        &self,
        ability: impl Ability<Self, Args, M>,
        args: Args,
    ) -> impl Future<Output = Result<bool, Error>> + Send
       where Args: Send { ... }
    fn authorize<Args, M>(
        &self,
        ability: impl Ability<Self, Args, M>,
        args: Args,
    ) -> impl Future<Output = Result<(), Error>> + Send
       where Args: Send { ... }
}
```

A type whose abilities [policies](../auth/attr.policy.md "attr laravel::auth::policy") check, such as your user type.

Every [`Authenticatable`](../auth/trait.Authenticatable.md "trait laravel::auth::Authenticatable") type implements `Authorizable`. Another type, such as a team, implements it with an empty `impl`:

``` rust
use laravel::auth::Authorizable;

pub struct Team {
    pub projects: usize,
}

impl Authorizable for Team {}
```

Pass `can` and `authorize` a policy method, followed by the method’s other arguments:

``` rust
if user.can(PostPolicy::update, &post).await? {
    // ...
}

user.authorize(PostPolicy::update, &post).await?;
```

<a id="provided-methods"></a>

## Provided Methods

<a id="method.can"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#316)

#### `fn can<Args, M>( &self, ability: impl Ability<Self, Args, M>, args: Args, ) -> impl Future<Output = Result<bool, Error>> + Send`

where Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Whether the policy method allows the action.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the policy method fails, such as when a lookup inside it fails. A denial returns `Ok(false)`, not an error.

<a id="method.authorize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#331)

#### `fn authorize<Args, M>( &self, ability: impl Ability<Self, Args, M>, args: Args, ) -> impl Future<Output = Result<(), Error>> + Send`

where Args: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Returns `Ok` when the policy method allows the action.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns a `403` with “This action is unauthorized.” when the method denies the action, unless the method returns an [`Access`](../auth/struct.Access.md "struct laravel::auth::Access") with another status or message. Fails with the method’s error when the method fails.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Authorizable-for-U"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#340)

### impl\<U\> [Authorizable](../auth/trait.Authorizable.md) for U

where U: [Authenticatable](../auth/trait.Authenticatable.md),
