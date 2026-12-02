> Laravel Rust 0.1.4 · `laravel::auth::Access` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.Access.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#31)

[laravel](../index.md)::[auth](index.md)

# Struct Access 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#31)

``` rust
pub struct Access(/* private fields */);
```

A policy’s decision, including the response that a denial produces.

Return `Access` from a [policy](attr.policy.md "attr laravel::auth::policy") method to tell the user why the action was denied, or to hide a record behind a `404`. A method that only allows or denies can return `bool` instead.

``` rust
use laravel::auth::Access;

fn update(user: &User, post: &Post) -> Access {
    if user.id == post.user_id {
        Access::allow()
    } else {
        Access::deny("You do not own this post.")
    }
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#41)

### `impl Access`

<a id="method.allow"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#43)

#### `pub fn allow() -> Access`

Allows the action.

<a id="method.deny"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#48)

#### `pub fn deny(message: impl Into<String>) -> Access`

Denies the action with a `403` and this message.

<a id="method.deny_with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#57)

#### `pub fn deny_with_status(status: impl IntoStatusCode) -> Access`

Denies the action with this status, such as `401`, and the status’s own message.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the number isn’t a status code.

<a id="method.deny_as_not_found"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#62)

#### `pub fn deny_as_not_found() -> Access`

Denies the action with a `404`, as if the record didn’t exist.

<a id="method.allowed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#67)

#### `pub fn allowed(&self) -> bool`

Returns whether the action is allowed.

<a id="method.authorize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#78)

#### `pub fn authorize(self) -> Result<(), Error>`

Returns `Ok` when the action is allowed.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the error that renders the denial when the action is denied. The error is a `403` with “This action is unauthorized.” unless the denial gives another status or message.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

### `impl Clone for Access`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

#### `fn clone(&self) -> Access`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

### `impl Debug for Access`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decision-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#122)

### `impl Decision for Access`

<a id="method.into_access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#123)

#### `fn into_access(self) -> Result<Access, Error>`

Converts the decision into an [`Access`](struct.Access.md "struct laravel::auth::Access"). [Read more](trait.Decision.md#tymethod.into_access)

<a id="impl-Eq-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

### `impl Eq for Access`

<a id="impl-From%3Cbool%3E-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#87)

### `impl From<bool> for Access`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#88)

#### `fn from(allowed: bool) -> Access`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

### `impl PartialEq for Access`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

#### `fn eq(&self, other: &Access) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Access"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/policy.rs#30)

### `impl StructuralPartialEq for Access`
