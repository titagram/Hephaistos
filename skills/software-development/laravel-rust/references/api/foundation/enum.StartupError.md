> Laravel Rust 0.1.4 · `laravel::foundation::StartupError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/enum.StartupError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1300)

[laravel](../index.md)::[foundation](index.md)

# Enum StartupError 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1300)

``` rust
#[non_exhaustive]pub enum StartupError {
    Commands(String),
    Schedule(String),
    Ticks(String),
    Session(String),
    Features(String),
    Cache(String),
    Search(String),
    Queue(String),
    Workflow(String),
    Migrations(String),
    RefreshDatabase(String),
    Seeders(String),
    SeedOnce,
    Broadcast(String),
    Mail(String),
    Sms(String),
    Hashing(String),
    Env(InvalidEnv),
    Auth(Vec<String>),
    Routes(Vec<String>),
    Services(Vec<String>),
    DuplicateLogChannel(&'static str),
}
```

Why an application couldn’t be created.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Commands"></a>

### Commands([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Console command definitions conflict or contain invalid argument declarations.

<a id="variant.Schedule"></a>

### Schedule([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A scheduled task has an invalid frequency or option or names an unknown command, or one of its callbacks injects a service that isn’t registered.

<a id="variant.Ticks"></a>

### Ticks([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A tick’s name, interval, or jitter is invalid, two ticks have the same name, or a tick injects a service that isn’t registered.

<a id="variant.Session"></a>

### Session([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The selected session driver isn’t registered.

<a id="variant.Features"></a>

### Features([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The selected feature store isn’t registered.

<a id="variant.Cache"></a>

### Cache([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A cache store uses a driver that isn’t registered.

<a id="variant.Search"></a>

### Search([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The configured search engine names a driver that isn’t registered.

<a id="variant.Queue"></a>

### Queue([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The default queue connection isn’t defined, a connection is invalid, or two jobs share a name.

<a id="variant.Workflow"></a>

### Workflow([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The default workflow store isn’t defined, a store uses a driver that isn’t registered, or two workflows share a name.

<a id="variant.Migrations"></a>

### Migrations([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Two migrations have the same name.

<a id="variant.RefreshDatabase"></a>

### RefreshDatabase([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The application refreshes the database outside the `testing` environment, where it could drop the tables of a database that isn’t a test’s.

<a id="variant.Seeders"></a>

### Seeders([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Two seeders have the same name, or more than one is the default.

<a id="variant.SeedOnce"></a>

### SeedOnce

The application calls `seed_once` without `refresh_database`.

<a id="variant.Broadcast"></a>

### Broadcast([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Broadcasting selects a connection that isn’t defined, or its Reverb settings are invalid.

<a id="variant.Mail"></a>

### Mail([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The default mailer isn’t defined, a mailer uses a driver that isn’t registered, a failover mailer’s list is invalid, or the mail queue connection isn’t defined.

<a id="variant.Sms"></a>

### Sms([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The default SMS sender isn’t defined, or the SMS queue connection isn’t defined.

<a id="variant.Hashing"></a>

### Hashing([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

Bcrypt’s rounds are out of the range it accepts.

<a id="variant.Env"></a>

### Env([InvalidEnv](../config/struct.InvalidEnv.md))

Environment variables are set to values that are invalid for their settings.

<a id="variant.Auth"></a>

### Auth([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>)

Two handlers are marked as the same `#[laravel::auth::page(..)]`.

Serving requests also fails when no route uses a marked handler, or when a page’s route lacks a parameter that its links fill. It also fails when the application has a verification page but its user type doesn’t derive `MustVerifyEmail`, or derives it without a verification page.

<a id="variant.Routes"></a>

### Routes([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>)

Routes are invalid, such as two for the same method and URI.

<a id="variant.Services"></a>

### Services([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>)

Two discovered services in one crate are registered under the same type.

<a id="variant.DuplicateLogChannel"></a>

### DuplicateLogChannel(&'static [str](https://doc.rust-lang.org/nightly/std/primitive.str.html))

Two log channels write to the same destination, such as `stderr`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl Clone for StartupError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl Debug for StartupError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl Display for StartupError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn fmt(&self, __formatter: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl Eq for StartupError`

<a id="impl-Error-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl Error for StartupError`

<a id="method.source"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)

<a id="impl-From%3CInvalidEnv%3E-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1359)

### `impl From<InvalidEnv> for StartupError`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn from(source: InvalidEnv) -> Self`

Converts to this type from the input type.

<a id="impl-PartialEq-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl PartialEq for StartupError`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

#### `fn eq(&self, other: &Self) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-StartupError"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1298)

### `impl StructuralPartialEq for StartupError`
