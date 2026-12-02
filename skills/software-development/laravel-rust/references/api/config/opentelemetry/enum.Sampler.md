> Laravel Rust 0.1.4 · `laravel::config::opentelemetry::Sampler` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/opentelemetry/enum.Sampler.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#167)

[laravel](../../index.md)::[config](../index.md)::[opentelemetry](index.md)

# Enum Sampler 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#167)

``` rust
pub enum Sampler {
    AlwaysOn,
    AlwaysOff,
    TraceIdRatio(f64),
    ParentBasedAlwaysOn,
    ParentBasedAlwaysOff,
    ParentBasedTraceIdRatio(f64),
}
```

Which traces the exporter keeps, as `OTEL_TRACES_SAMPLER` names them.

A ratio is the fraction of traces to keep, from `0.0` to `1.0`, which `OTEL_TRACES_SAMPLER_ARG` sets and which defaults to `1.0`. A `parentbased_` sampler applies only to traces that start in this service, and follows the sampling decision of an incoming trace.

``` rust
use laravel::config::Env;
use laravel::config::opentelemetry::{OpenTelemetry, Sampler};

let config = OpenTelemetry::from_env(&Env::from_iter([
    ("OTEL_TRACES_SAMPLER", "parentbased_traceidratio"),
    ("OTEL_TRACES_SAMPLER_ARG", "0.1"),
]));

assert_eq!(config.sampler, Sampler::ParentBasedTraceIdRatio(0.1));
```

<a id="variants"></a>

## Variants

<a id="variant.AlwaysOn"></a>

### AlwaysOn

`always_on`: keep every trace.

<a id="variant.AlwaysOff"></a>

### AlwaysOff

`always_off`: keep no traces.

<a id="variant.TraceIdRatio"></a>

### TraceIdRatio([f64](https://doc.rust-lang.org/nightly/std/primitive.f64.html))

`traceidratio`: keep this fraction of traces.

<a id="variant.ParentBasedAlwaysOn"></a>

### ParentBasedAlwaysOn

`parentbased_always_on`: keep every trace that starts here.

<a id="variant.ParentBasedAlwaysOff"></a>

### ParentBasedAlwaysOff

`parentbased_always_off`: keep no trace that starts here.

<a id="variant.ParentBasedTraceIdRatio"></a>

### ParentBasedTraceIdRatio([f64](https://doc.rust-lang.org/nightly/std/primitive.f64.html))

`parentbased_traceidratio`: keep this fraction of the traces that start here.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sampler"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

### `impl Clone for Sampler`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

#### `fn clone(&self) -> Sampler`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Sampler"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

### `impl Copy for Sampler`

<a id="impl-Debug-for-Sampler"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

### `impl Debug for Sampler`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Sampler"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

### `impl PartialEq for Sampler`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

#### `fn eq(&self, other: &Sampler) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Sampler"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#166)

### `impl StructuralPartialEq for Sampler`
