> Laravel Rust 0.1.4 · `laravel::config::opentelemetry::OpenTelemetry` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/opentelemetry/struct.OpenTelemetry.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#121)

[laravel](../../index.md)::[config](../index.md)::[opentelemetry](index.md)

# Struct OpenTelemetry 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#121)

``` rust
pub struct OpenTelemetry {
    pub endpoint: Option<String>,
    pub headers: BTreeMap<String, String>,
    pub service_name: Option<String>,
    pub resource_attributes: BTreeMap<String, String>,
    pub sampler: Sampler,
}
```

Where and how the application exports traces to OpenTelemetry.

[`OpenTelemetry::from_env`](#method.from_env "associated function laravel::config::opentelemetry::OpenTelemetry::from_env") reads the section from the environment. Laravel exports traces over OTLP, using HTTP with protobuf, once an endpoint is set:

``` text
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

The endpoint, headers, service name, resource attributes, and sampler come from the application’s environment, which includes `.env` and any variables given to the builder, and the exported resource has no attributes from anywhere else. The exporter reads its remaining transport variables, such as `OTEL_EXPORTER_OTLP_TIMEOUT`, directly from the process’s environment.

<a id="fields"></a>

## Fields

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The full URL to export traces to, or `None` to not export them.

The URL comes from `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`. When that variable isn’t set, it comes from `OTEL_EXPORTER_OTLP_ENDPOINT` with `/v1/traces` added. The field is `None` when `OTEL_SDK_DISABLED` is `true` or `OTEL_TRACES_EXPORTER` is `none`.

<a id="structfield.headers"></a>

[§](#structfield.headers)`headers: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

HTTP headers sent with every trace export, merged from `OTEL_EXPORTER_OTLP_HEADERS` and `OTEL_EXPORTER_OTLP_TRACES_HEADERS` (for example, `x-api-key=secret,x-team=storefront`).

<a id="structfield.service_name"></a>

[§](#structfield.service_name)`service_name: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The service name to export traces under, read from `OTEL_SERVICE_NAME`. When `None`, Laravel uses `service.name` from [`resource_attributes`](#structfield.resource_attributes "field laravel::config::opentelemetry::OpenTelemetry::resource_attributes"), or the application’s [name](../app/struct.App.md#structfield.name "field laravel::config::app::App::name") if that is also unset.

<a id="structfield.resource_attributes"></a>

[§](#structfield.resource_attributes)`resource_attributes: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Additional service attributes describing the service, read from `OTEL_RESOURCE_ATTRIBUTES` (for example, `deployment.environment.name=production`).

<a id="structfield.sampler"></a>

[§](#structfield.sampler)`sampler: `[<code>Sampler</code>](enum.Sampler.md)

Which traces to keep, read from `OTEL_TRACES_SAMPLER` and, for the ratio samplers, `OTEL_TRACES_SAMPLER_ARG`. Defaults to [`Sampler::ParentBasedAlwaysOn`](enum.Sampler.md#variant.ParentBasedAlwaysOn "variant laravel::config::opentelemetry::Sampler::ParentBasedAlwaysOn"), which keeps every trace that starts in this service and follows the caller’s decision otherwise.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl OpenTelemetry`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

#### `pub fn from_env(env: &Env) -> OpenTelemetry`

Read the section from the environment, starting from its defaults.

| Field                 | Variable                      | Default                        |
|-----------------------|-------------------------------|--------------------------------|
| `endpoint`            | read by `traces_endpoint`     | none                           |
| `headers`             | read by `traces_headers`      | `BTreeMap::new()`              |
| `service_name`        | `OTEL_SERVICE_NAME`           | none                           |
| `resource_attributes` | read by `resource_attributes` | `BTreeMap::new()`              |
| `sampler`             | read by `sampler`             | `Sampler::ParentBasedAlwaysOn` |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl Clone for OpenTelemetry`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

#### `fn clone(&self) -> OpenTelemetry`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl Debug for OpenTelemetry`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl Default for OpenTelemetry`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

#### `fn default() -> OpenTelemetry`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-PartialEq-for-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl PartialEq for OpenTelemetry`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

#### `fn eq(&self, other: &OpenTelemetry) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-OpenTelemetry"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/opentelemetry.rs#120)

### `impl StructuralPartialEq for OpenTelemetry`
