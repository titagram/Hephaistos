> Laravel Rust 0.1.4 · `laravel::foundation::LogLayers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.LogLayers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#47)

[laravel](../index.md)::[foundation](index.md)

# Struct LogLayers 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#47)

``` rust
pub struct LogLayers { /* private fields */ }
```

Extra destinations for log events, alongside the configured channels.

Each destination is a `tracing` [`Layer`](https://docs.rs/tracing-subscriber/0.3.23/x86_64-unknown-linux-gnu/tracing_subscriber/layer/trait.Layer.html "trait tracing_subscriber::layer::Layer"), such as Sentry’s.

``` rust
use tracing_subscriber::Layer;
use tracing_subscriber::filter::LevelFilter;

laravel::Application::configure().with_logging(|logging, _| {
    logging.layer(sentry_layer().with_filter(LevelFilter::ERROR));
});
```

Service providers can add layers too, so a package can bring its own.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LogLayers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#53)

### `impl LogLayers`

<a id="method.layer"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#57)

#### `pub fn layer<L>(&mut self, layer: L) -> &mut Self`

where L: [Layer](https://docs.rs/tracing-subscriber/0.3.23/x86_64-unknown-linux-gnu/tracing_subscriber/layer/trait.Layer.html)\<[Registry](https://docs.rs/tracing-subscriber/0.3.23/x86_64-unknown-linux-gnu/tracing_subscriber/registry/sharded/struct.Registry.html)\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Send log events to this layer as well as the configured channels.

To choose which events the layer gets, such as only errors, filter the layer itself.

<a id="method.tracer_provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#86)

#### `pub fn tracer_provider(&mut self, provider: SdkTracerProvider) -> &mut Self`

Export spans to this OpenTelemetry tracer provider, instead of the OTLP exporter that the `OTEL_*` variables configure.

Dropping the logger’s [guard](struct.LogGuard.md "struct laravel::foundation::LogGuard") shuts the provider down, which exports the spans it still holds.

[`Application::run`](struct.Application.md#method.run "method laravel::foundation::Application::run") installs the logger before its Tokio runtime starts, and a batch exporter runs on its own thread. An exporter that needs a Tokio runtime, such as OTLP over gRPC with `tonic`, therefore panics.

``` rust
use opentelemetry_sdk::trace::{InMemorySpanExporter, SdkTracerProvider};

let exporter = InMemorySpanExporter::default();
let provider = SdkTracerProvider::builder().with_simple_exporter(exporter).build();

laravel::Application::configure().with_logging(|logging, _| {
    logging.tracer_provider(provider);
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-LogLayers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#92)

### `impl Debug for LogLayers`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#93)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-LogLayers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#46)

### `impl Default for LogLayers`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#46)

#### `fn default() -> Self`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
