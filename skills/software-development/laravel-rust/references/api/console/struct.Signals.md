> Laravel Rust 0.1.4 · `laravel::console::Signals` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Signals.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#109)

[laravel](../index.md)::[console](index.md)

# Struct Signals 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#109)

``` rust
pub struct Signals(/* private fields */);
```

One or more signals accepted by [`Console::trap`](struct.Console.md#method.trap "method laravel::console::Console::trap").

`trap` accepts a single signal, an array, a vector, or a slice, and converts it into this type.

``` rust
use laravel::console::{Signal, Signals};

let signals: Signals = [Signal::Interrupt].into();
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Signals"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#108)

### `impl Debug for Signals`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#108)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#135)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&\[[Signal](enum.Signal.md); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]\> for [Signals](struct.Signals.md)

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#136)

#### `fn from(signals: &[Signal; N]) -> Signals`

Converts to this type from the input type.

<a id="impl-From%3C%26%5BSignal%5D%3E-for-Signals"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#129)

### `impl From<&[Signal]> for Signals`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#130)

#### `fn from(signals: &[Signal]) -> Signals`

Converts to this type from the input type.

<a id="impl-From%3CSignal%3E-for-Signals"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#111)

### `impl From<Signal> for Signals`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#112)

#### `fn from(signal: Signal) -> Signals`

Converts to this type from the input type.

<a id="impl-From%3CVec%3CSignal%3E%3E-for-Signals"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#123)

### `impl From<Vec<Signal>> for Signals`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#124)

#### `fn from(signals: Vec<Signal>) -> Signals`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#117)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<\[[Signal](enum.Signal.md); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]\> for [Signals](struct.Signals.md)

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#118)

#### `fn from(signals: [Signal; N]) -> Signals`

Converts to this type from the input type.
