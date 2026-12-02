> Laravel Rust 0.1.4 · `laravel::config::session::Session` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/session/struct.Session.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#17)

[laravel](../../index.md)::[config](../index.md)::[session](index.md)

# Struct Session 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#17)

``` rust
pub struct Session {
    pub driver: Driver,
    pub lifetime: ExactDuration,
    pub expire_on_close: bool,
    pub encrypt: bool,
    pub files: PathBuf,
    pub connection: Option<String>,
    pub table: String,
    pub lottery: Lottery,
    pub cookie: String,
    pub path: String,
    pub domain: Option<String>,
    pub secure: Option<bool>,
    pub http_only: bool,
    pub same_site: SameSite,
}
```

Where sessions are stored, how long they last, and the session cookie’s attributes.

[`Session::from_env`](#method.from_env "associated function laravel::config::session::Session::from_env") reads the section from the environment. Read it as `laravel::config().session`.

<a id="fields"></a>

## Fields

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>Driver</code>](enum.Driver.md)

Where session data is stored. The default is the encrypted session cookie.

<a id="structfield.lifetime"></a>

[§](#structfield.lifetime)`lifetime: `[<code>ExactDuration</code>](../../time/struct.ExactDuration.md)

How long an idle session lasts, read from `SESSION_LIFETIME` in minutes.

<a id="structfield.expire_on_close"></a>

[§](#structfield.expire_on_close)`expire_on_close: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the session ends when the browser closes.

<a id="structfield.encrypt"></a>

[§](#structfield.encrypt)`encrypt: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether to encrypt session data in the `file`, `database`, `redis`, and custom stores. The `cookie` driver always encrypts.

<a id="structfield.files"></a>

[§](#structfield.files)`files: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The directory where the `file` driver stores sessions. A relative path resolves against the application’s [base path](../app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path").

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The database connection the `database` driver uses, or the Redis connection the `redis` driver uses. `None` uses the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table the `database` driver uses, optionally qualified by its schema, such as `app.sessions`. The name may contain only letters, digits, and underscores, and any other name stops the application from starting.

<a id="structfield.lottery"></a>

[§](#structfield.lottery)`lottery: `[<code>Lottery</code>](../../lottery/struct.Lottery.md)

The odds that a request also cleans up expired sessions. The default is 2 in 100.

<a id="structfield.cookie"></a>

[§](#structfield.cookie)`cookie: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the session cookie, read from `SESSION_COOKIE`. The default comes from `APP_NAME`, so `My App` uses `my_app_session`.

<a id="structfield.path"></a>

[§](#structfield.path)`path: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The path that the browser sends the session cookie for.

<a id="structfield.domain"></a>

[§](#structfield.domain)`domain: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The domain that the browser sends the session cookie for. `None` sends it only to the host that set it.

<a id="structfield.secure"></a>

[§](#structfield.secure)`secure: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)`>`

Whether the browser sends the cookie only over HTTPS. `None` decides from `APP_URL`, and sends the cookie only over HTTPS when `APP_URL` starts with `https`.

<a id="structfield.http_only"></a>

[§](#structfield.http_only)`http_only: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the browser hides the cookie from JavaScript.

<a id="structfield.same_site"></a>

[§](#structfield.same_site)`same_site: `[<code>SameSite</code>](../../cookie/enum.SameSite.md)

The cookie’s `SameSite` attribute.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl Session`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

#### `pub fn from_env(env: &Env) -> Session`

Read the section from the environment, starting from its defaults.

| Field             | Variable                       | Default                             |
|-------------------|--------------------------------|-------------------------------------|
| `driver`          | `SESSION_DRIVER`               | `Driver::Cookie`                    |
| `lifetime`        | `SESSION_LIFETIME`, in minutes | `120` minutes                       |
| `expire_on_close` | `SESSION_EXPIRE_ON_CLOSE`      | `false`                             |
| `encrypt`         | `SESSION_ENCRYPT`              | `false`                             |
| `files`           |                                | `storage/framework/sessions`        |
| `connection`      | `SESSION_CONNECTION`           | none                                |
| `table`           | `SESSION_TABLE`                | `sessions`                          |
| `lottery`         |                                | `Lottery::odds(2, 100)`             |
| `cookie`          | read by `cookie_from_env`      | `cookie_name(&App::default().name)` |
| `path`            | `SESSION_PATH`                 | `/`                                 |
| `domain`          | `SESSION_DOMAIN`               | none                                |
| `secure`          | `SESSION_SECURE_COOKIE`        | none                                |
| `http_only`       | `SESSION_HTTP_ONLY`            | `true`                              |
| `same_site`       | `SESSION_SAME_SITE`            | `SameSite::Lax`                     |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl Clone for Session`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

#### `fn clone(&self) -> Session`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl Debug for Session`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl Default for Session`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

#### `fn default() -> Session`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl Eq for Session`

<a id="impl-PartialEq-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl PartialEq for Session`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

#### `fn eq(&self, other: &Session) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/session.rs#16)

### `impl StructuralPartialEq for Session`
