> Laravel Rust 0.1.4 · `laravel::auth::policy` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/attr.policy.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#88)

[laravel](../index.md)::[auth](index.md)

# Attribute Macro policy 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#88)

``` rust
#[policy]
```

Turns an `impl` block’s methods into a policy’s abilities, which [`can`](trait.Authorizable.md#method.can "method laravel::auth::Authorizable::can") and [`authorize`](trait.Authorizable.md#method.authorize "method laravel::auth::Authorizable::authorize") check.

``` rust
use laravel::auth::{Access, Authorizable, policy};

pub struct PostPolicy;

#[policy]
impl PostPolicy {
    fn before(user: &User) -> Option<bool> {
        user.is_admin.then_some(true)
    }

    pub fn view(user: Option<&User>, post: &Post) -> bool {
        post.published || user.is_some_and(|user| user.id == post.user_id)
    }

    pub fn update(user: &User, post: &Post) -> Access {
        if user.id == post.user_id { Access::allow() } else { Access::deny("You do not own this post.") }
    }
}
```

Each method takes the user, as `&User` or `Option<&User>`, and up to three more arguments. It returns `bool`, [`Access`](struct.Access.md "struct laravel::auth::Access"), or a `laravel::Result` of either, and may be async. A method that takes `&User` denies guests without running.

The optional `before` method takes the user, and optionally the ability’s name as a `&str`. It runs at the start of every other method when there’s a user. `Some(true)` allows the action, `Some(false)` denies it, and `None` lets the method decide. The macro keeps every signature as written and checks that every method’s first parameter has the same user type, and that async methods’ futures are `Send`.

A policy checks one type, so a method that takes another doesn’t compile:

[ⓘ](attr.policy.md)

``` rust
pub struct ProjectPolicy;

#[policy]
impl ProjectPolicy {
    pub fn view(user: &User) -> bool { true }
    pub fn create(team: &Team) -> bool { true }
}
```

Neither does an async method whose future isn’t `Send`:

[ⓘ](attr.policy.md)

``` rust
pub struct PostPolicy;

#[policy]
impl PostPolicy {
    pub async fn create(user: &User) -> bool {
        let id = std::rc::Rc::new(user.id);
        std::future::ready(()).await;
        *id > 0
    }
}
```
