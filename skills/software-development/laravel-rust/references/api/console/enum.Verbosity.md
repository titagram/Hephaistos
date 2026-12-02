> Laravel Rust 0.1.4 · `laravel::console::Verbosity` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/enum.Verbosity.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#14)

[laravel](../index.md)::[console](index.md)

# Enum Verbosity 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#14)

``` rust
pub enum Verbosity {
    Quiet,
    Normal,
    Verbose,
    VeryVerbose,
    Debug,
}
```

How much a command writes, selected by the global `-q` and `-v` flags.

The levels are ordered from `Quiet` to `Debug`, and each level writes everything that the levels below it write. `Quiet` writes only errors.

``` rust
use laravel::console::Verbosity;

assert_eq!(console.is_verbose(), console.verbosity() >= Verbosity::Verbose);
```

<a id="variants"></a>

## Variants

<a id="variant.Quiet"></a>

### Quiet

Only errors, with `-q` or `--quiet`.

<a id="variant.Normal"></a>

### Normal

Normal output. This is the default level.

<a id="variant.Verbose"></a>

### Verbose

Normal output and [`Console::verbose`](struct.Console.md#method.verbose "method laravel::console::Console::verbose") lines, with `-v`.

<a id="variant.VeryVerbose"></a>

### VeryVerbose

Everything `Verbose` writes, and [`Console::very_verbose`](struct.Console.md#method.very_verbose "method laravel::console::Console::very_verbose") lines, with `-vv`.

<a id="variant.Debug"></a>

### Debug

Everything `VeryVerbose` writes, and [`Console::debug`](struct.Console.md#method.debug "method laravel::console::Console::debug") lines, with `-vvv` or more.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Clone for Verbosity`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn clone(&self) -> Verbosity`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Copy for Verbosity`

<a id="impl-Debug-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Debug for Verbosity`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Default for Verbosity`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn default() -> Verbosity`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Eq for Verbosity`

<a id="impl-Ord-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl Ord for Verbosity`

<a id="method.cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn cmp(&self, other: &Verbosity) -> Ordering`

This method returns an [`Ordering`](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html "enum core::cmp::Ordering") between `self` and `other`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#tymethod.cmp)

<a id="method.max"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1098-1100)

#### `fn max(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the maximum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.max)

<a id="method.min"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1137-1139)

#### `fn min(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the minimum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.min)

<a id="method.clamp"></a>

1.50.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1163-1165)

#### `fn clamp(self, min: Self, max: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Restrict a value to a certain interval. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp)

<a id="method.clamp_to"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1198-1201)

#### `fn clamp_to<R>(self, range: R) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), R: [ClampBounds](https://doc.rust-lang.org/nightly/core/cmp/clamp/trait.ClampBounds.html)\<Self\>,

🔬This is a nightly-only experimental API. (`clamp_to`)

Restrict a value to a certain range. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp_to)

<a id="impl-PartialEq-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl PartialEq for Verbosity`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn eq(&self, other: &Verbosity) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialOrd-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl PartialOrd for Verbosity`

<a id="method.partial_cmp"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

#### `fn partial_cmp(&self, other: &Verbosity) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-StructuralPartialEq-for-Verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/verbosity.rs#13)

### `impl StructuralPartialEq for Verbosity`
