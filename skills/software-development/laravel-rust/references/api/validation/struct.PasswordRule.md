> Laravel Rust 0.1.4 · `laravel::validation::PasswordRule` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.PasswordRule.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#43)

[laravel](../index.md)::[validation](index.md)

# Struct PasswordRule 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#43)

``` rust
pub struct PasswordRule { /* private fields */ }
```

What a new password must contain, such as at least 8 characters with a number.

The `password` validation rule checks a field against the application’s defaults. Register a `PasswordRule` in your services to choose them. Without one, a password needs at least 8 characters:

``` rust
use laravel::Application;
use laravel::validation::PasswordRule;

let app = Application::configure()
    .with_services(|app| {
        app.instance(PasswordRule::min(8).letters().mixed_case().numbers());
    });
```

A password that misses several requirements gets a message for each one, as in Laravel Classic. To use other requirements for one field, pass them to the rule, as in `#[validate(password(min = 12, symbols))]`, or convert a `PasswordRule` into a [`Rule`](struct.Rule.md "struct laravel::validation::Rule") with `Rule::from`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#59)

### `impl PasswordRule`

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#62)

#### `pub const fn min(min: usize) -> PasswordRule`

Requires at least `min` characters, and at least one.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#75)

#### `pub const fn max(self, max: usize) -> PasswordRule`

Allows at most `max` characters.

<a id="method.letters"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#82)

#### `pub const fn letters(self) -> PasswordRule`

Requires at least one letter.

<a id="method.mixed_case"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#89)

#### `pub const fn mixed_case(self) -> PasswordRule`

Requires at least one uppercase and one lowercase letter.

<a id="method.numbers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#96)

#### `pub const fn numbers(self) -> PasswordRule`

Requires at least one number.

<a id="method.symbols"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#103)

#### `pub const fn symbols(self) -> PasswordRule`

Requires at least one symbol, such as punctuation or a space.

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#110)

#### `pub fn message(self, message: impl Into<String>) -> Rule`

Replaces the message this rule reports when a password misses any requirement.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl Clone for PasswordRule`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

#### `fn clone(&self) -> PasswordRule`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl Copy for PasswordRule`

<a id="impl-Debug-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl Debug for PasswordRule`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#53)

### `impl Default for PasswordRule`

At least 8 characters, Laravel Classic’s default.

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#54)

#### `fn default() -> PasswordRule`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl Eq for PasswordRule`

<a id="impl-From%3CPasswordRule%3E-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1470)

### `impl From<PasswordRule> for Rule`

Converts password requirements into a rule for one field, in place of the application’s defaults that [`Rule::password`](struct.Rule.md#method.password "associated function laravel::validation::Rule::password") checks.

``` rust
use laravel::validation::{PasswordRule, Rule, Rules};

let rules = Rules::new().field("password", [Rule::required(), Rule::from(PasswordRule::min(12).symbols())]);
```

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1471)

#### `fn from(rule: PasswordRule) -> Rule`

Converts to this type from the input type.

<a id="impl-PartialEq-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl PartialEq for PasswordRule`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

#### `fn eq(&self, other: &PasswordRule) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-PasswordRule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/passwords.rs#42)

### `impl StructuralPartialEq for PasswordRule`
