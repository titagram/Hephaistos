> Laravel Rust 0.1.4 · `laravel::config::app::App` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/app/struct.App.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#17)

[laravel](../../index.md)::[config](../index.md)::[app](index.md)

# Struct App 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#17)

``` rust
pub struct App {
    pub name: String,
    pub env: Environment,
    pub debug: bool,
    pub url: String,
    pub key: Option<String>,
    pub previous_keys: Vec<String>,
    pub cipher: Cipher,
    pub signed_url_ignore: Vec<String>,
    pub base_path: PathBuf,
    pub laravel_cloud: bool,
}
```

The application’s name, environment, URL, and encryption key.

[`App::from_env`](#method.from_env "associated function laravel::config::app::App::from_env") reads the section from the environment. Read it as `laravel::config().app`.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The application’s name, such as `Laravel`.

<a id="structfield.env"></a>

[§](#structfield.env)`env: `[<code>Environment</code>](enum.Environment.md)

The environment the application runs in, such as local or production.

<a id="structfield.debug"></a>

[§](#structfield.debug)`debug: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether server errors render a detailed page with the error, its causes, and the request. Never enable this in production.

<a id="structfield.url"></a>

[§](#structfield.url)`url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The URL the application is served at, read from `APP_URL` without its trailing slash. URLs built outside a request, such as in a queued job, start with this URL.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The encryption key, such as `base64:...`. Run `cargo run -- key:generate` to set it.

<a id="structfield.previous_keys"></a>

[§](#structfield.previous_keys)`previous_keys: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Earlier encryption keys, separated by commas. After you rotate `key`, the application can still decrypt values that one of these keys encrypted.

<a id="structfield.cipher"></a>

[§](#structfield.cipher)`cipher: `[<code>Cipher</code>](../../crypt/enum.Cipher.md)

The encryption cipher.

<a id="structfield.signed_url_ignore"></a>

[§](#structfield.signed_url_ignore)`signed_url_ignore: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Query parameters, separated by commas, that may be added to or changed on any [signed URL](../../url/fn.signed_route.md) without invalidating it. For example, an email service might add `utm_source` to every link.

<a id="structfield.base_path"></a>

[§](#structfield.base_path)`base_path: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The application’s root directory, which holds the `public`, `storage`, and `resources` directories. Relative paths given to [`File`](../../http/struct.File.md) resolve against it too. Set it when the application doesn’t start from its root directory, such as under a process manager.

<a id="structfield.laravel_cloud"></a>

[§](#structfield.laravel_cloud)`laravel_cloud: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the application runs on [Laravel Cloud](https://cloud.laravel.com), which sets `LARAVEL_CLOUD=1`. When it does, the application trusts Laravel Cloud’s load balancers as proxies, unless the application configures its own trusted proxies.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl App`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

#### `pub fn from_env(env: &Env) -> App`

Read the section from the environment, starting from its defaults.

| Field               | Variable                                 | Default                   |
|---------------------|------------------------------------------|---------------------------|
| `name`              | `APP_NAME`                               | `Laravel`                 |
| `env`               | `APP_ENV`                                | `Environment::Production` |
| `debug`             | `APP_DEBUG`                              | `false`                   |
| `url`               | read by `url_from_env`                   | `http://localhost`        |
| `key`               | `APP_KEY`                                | none                      |
| `previous_keys`     | `APP_PREVIOUS_KEYS`, comma-separated     | none                      |
| `cipher`            | `APP_CIPHER`                             | `Cipher::Aes256Cbc`       |
| `signed_url_ignore` | `APP_SIGNED_URL_IGNORE`, comma-separated | none                      |
| `base_path`         | `APP_BASE_PATH`                          | `.`                       |
| `laravel_cloud`     | `LARAVEL_CLOUD`                          | `false`                   |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="impl-App-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#60)

### `impl App`

<a id="method.storage_path"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#63)

#### `pub fn storage_path(&self, path: impl AsRef<Path>) -> PathBuf`

Returns a path in the `storage` directory of the [base path](#structfield.base_path "field laravel::config::app::App::base_path"), such as `storage_path("app/invoices")`.

<a id="method.public_path"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#69)

#### `pub fn public_path(&self, path: impl AsRef<Path>) -> PathBuf`

Returns a path in the `public` directory of the [base path](#structfield.base_path "field laravel::config::app::App::base_path"), such as `public_path("build")`. The server serves the files in `public` without changing them.

<a id="method.resource_path"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#75)

#### `pub fn resource_path(&self, path: impl AsRef<Path>) -> PathBuf`

Returns a path in the `resources` directory of the [base path](#structfield.base_path "field laravel::config::app::App::base_path"), such as `resource_path("views")`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl Clone for App`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

#### `fn clone(&self) -> App`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#171)

### `impl Debug for App`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#172)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl Default for App`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

#### `fn default() -> App`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl Eq for App`

<a id="impl-PartialEq-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl PartialEq for App`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

#### `fn eq(&self, other: &App) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-App"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/app.rs#16)

### `impl StructuralPartialEq for App`
