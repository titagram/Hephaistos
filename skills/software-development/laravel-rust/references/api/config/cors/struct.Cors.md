> Laravel Rust 0.1.4 · `laravel::config::cors::Cors` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cors/struct.Cors.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#36)

[laravel](../../index.md)::[config](../index.md)::[cors](index.md)

# Struct Cors 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#36)

``` rust
pub struct Cors {
    pub paths: Vec<String>,
    pub origins: Allowed<HeaderValue>,
    pub origin_patterns: Vec<OriginPattern>,
    pub methods: Allowed<Method>,
    pub headers: Allowed<HeaderName>,
    pub exposed_headers: Vec<HeaderName>,
    pub max_age: Option<ExactDuration>,
    pub credentials: bool,
}
```

Cross-origin resource sharing (CORS), which controls the other origins whose browser code may call the application.

For example, a single-page app on another domain might call the application’s API.

| Field             | Default |
|-------------------|---------|
| `paths`           | `api/*` |
| `origins`         | any     |
| `origin_patterns` | none    |
| `methods`         | any     |
| `headers`         | any     |
| `exposed_headers` | none    |
| `max_age`         | none    |
| `credentials`     | `false` |

``` rust
use laravel::config::Config;
use laravel::config::cors::Allowed;

fn configure(config: &mut Config) {
    config.cors.origins = Allowed::only(["https://app.example.com", "https://*.example.org"]);
    config.cors.credentials = true;
}
```

<a id="fields"></a>

## Fields

<a id="structfield.paths"></a>

[§](#structfield.paths)`paths: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The paths that answer cross-origin requests, such as `api/*`, where `*` is a wildcard. Leading and trailing slashes are ignored.

<a id="structfield.origins"></a>

[§](#structfield.origins)`origins: `[<code>Allowed</code>](enum.Allowed.md)`<`[<code>HeaderValue</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)`>`

The origins allowed to call the application. A `*` is a wildcard, as in `https://*.example.com`.

<a id="structfield.origin_patterns"></a>

[§](#structfield.origin_patterns)`origin_patterns: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>OriginPattern</code>](struct.OriginPattern.md)`>`

Regular expressions that match more origins allowed to call the application.

<a id="structfield.methods"></a>

[§](#structfield.methods)`methods: `[<code>Allowed</code>](enum.Allowed.md)`<`[<code>Method</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Method.html)`>`

The methods that allowed origins may use.

<a id="structfield.headers"></a>

[§](#structfield.headers)`headers: `[<code>Allowed</code>](enum.Allowed.md)`<`[<code>HeaderName</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)`>`

The request headers that allowed origins may send.

<a id="structfield.exposed_headers"></a>

[§](#structfield.exposed_headers)`exposed_headers: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>HeaderName</code>](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)`>`

The response headers that allowed origins’ JavaScript may read.

<a id="structfield.max_age"></a>

[§](#structfield.max_age)`max_age: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)`>`

How long browsers may cache the response to a preflight request. `None` sends no `Access-Control-Max-Age` header.

<a id="structfield.credentials"></a>

[§](#structfield.credentials)`credentials: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether requests may carry cookies and credentials.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

### `impl Clone for Cors`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

#### `fn clone(&self) -> Cors`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

### `impl Debug for Cors`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#58)

### `impl Default for Cors`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#59)

#### `fn default() -> Cors`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

### `impl Eq for Cors`

<a id="impl-PartialEq-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

### `impl PartialEq for Cors`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

#### `fn eq(&self, other: &Cors) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Cors"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#35)

### `impl StructuralPartialEq for Cors`
