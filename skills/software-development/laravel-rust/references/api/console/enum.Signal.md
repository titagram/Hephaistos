> Laravel Rust 0.1.4 · `laravel::console::Signal` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/enum.Signal.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#24)

[laravel](../index.md)::[console](index.md)

# Enum Signal 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#24)

``` rust
#[non_exhaustive]pub enum Signal {
    Interrupt,
    Terminate,
    Hangup,
    Quit,
    User1,
    User2,
    Unix(i32),
}
```

An operating-system signal a command can trap.

`Interrupt` is Ctrl+C on Unix and Windows. The other named signals exist only on Unix.

``` rust
use laravel::console::Signal;

let signal = Signal::Interrupt;
```

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Interrupt"></a>

### Interrupt

Ctrl+C, which is `SIGINT` on Unix.

<a id="variant.Terminate"></a>

### Terminate

A termination request, `SIGTERM`, which process managers send to stop a process.

<a id="variant.Hangup"></a>

### Hangup

A terminal hangup, `SIGHUP`, which some process managers also send to request a reload.

<a id="variant.Quit"></a>

### Quit

A quit request, `SIGQUIT`.

<a id="variant.User1"></a>

### User1

The first application-defined signal, `SIGUSR1`.

<a id="variant.User2"></a>

### User2

The second application-defined signal, `SIGUSR2`.

<a id="variant.Unix"></a>

### Unix([i32](https://doc.rust-lang.org/nightly/std/primitive.i32.html))

Another Unix signal, by number. Trapping an unsupported or uncatchable signal fails. A number that matches a named signal arrives as that named variant.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl Clone for Signal`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

#### `fn clone(&self) -> Signal`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl Copy for Signal`

<a id="impl-Debug-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl Debug for Signal`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl Eq for Signal`

<a id="impl-From%3CSignal%3E-for-Signals"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#111)

### `impl From<Signal> for Signals`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#112)

#### `fn from(signal: Signal) -> Signals`

Converts to this type from the input type.

<a id="impl-Hash-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl Hash for Signal`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl PartialEq for Signal`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

#### `fn eq(&self, other: &Signal) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Signal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#22)

### `impl StructuralPartialEq for Signal`
