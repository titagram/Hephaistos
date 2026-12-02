> Laravel Rust 0.1.4 · `laravel::config::Env` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/struct.Env.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#28)

[laravel](../index.md)::[config](index.md)

# Struct Env 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#28)

``` rust
pub struct Env { /* private fields */ }
```

The environment variables that configuration is read from.

[`Env::from_process`](#method.from_process "associated function laravel::config::Env::from_process") reads the process’s environment along with `.env`. In tests, build an `Env` from a fixed set of variables with [`Env::from_iter`](#method.from_iter "associated function laravel::config::Env::from_iter"):

``` rust
use laravel::config::Env;

let env = Env::from_iter([("SESSION_LIFETIME", "60"), ("APP_DEBUG", "maybe")]);

assert_eq!(env.get::<u64>("SESSION_LIFETIME"), Some(60));
assert_eq!(env.get::<bool>("APP_DEBUG"), None);
assert!(env.validate().is_err());
```

Reading a variable that’s set to an invalid value doesn’t fail at that point. The read returns `None`, so a default can follow, and the `Env` records the problem. Later, [`Env::validate`](#method.validate "method laravel::config::Env::validate") reports every recorded problem at once. The application validates its `Env` after its config files have run, so a typo stops the application at startup instead of leaving the default in place without a warning.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#53)

### `impl Env`

<a id="method.from_process"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#66)

#### `pub fn from_process() -> Env`

Returns the process’s environment, plus the variables that the `.env` file in the working directory sets. A variable already set in the process takes precedence over `.env`.

If `.env` can’t be read or contains a syntax error, `from_process` loads none of its variables, and [`Env::validate`](#method.validate "method laravel::config::Env::validate") reports the problem.

`from_process` leaves the process’s environment unchanged, so applications created in tests don’t change the environment that they share. `Application::run` does load `.env` into the process’s environment, so libraries that read the process’s environment directly see the variables.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#125)

#### `pub fn get<T>(&self, key: &str) -> Option<T>`

where T: [FromStr](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html), \<T as [FromStr](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html)\>::[Err](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#associatedtype.Err): [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),

Returns a variable parsed into `T`, or `None` when the variable is missing, empty, or invalid, so a default can follow:

``` rust
let lifetime: u64 = env.get("SESSION_LIFETIME").unwrap_or(120);
```

The values `null`, `empty`, `(null)`, and `(empty)`, in any letter case, count as no value. For example, `SESSION_DOMAIN=null` sets no domain.

`get` removes a matching pair of quotes around a value, as `.env` parsing does. So `APP_NAME="My App"` reads as `My App`, even when a tool such as `docker run --env-file` passes the quotes along.

A boolean reads `true`, `(true)`, `1`, `on`, and `yes` as `true`, and `false`, `(false)`, `0`, `off`, and `no` as `false`, in any letter case. When a value isn’t valid for `T`, `get` returns `None` and the `Env` records the problem for [`Env::validate`](#method.validate "method laravel::config::Env::validate").

<a id="method.require"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#157)

#### `pub fn require<T>(&self, key: &str) -> T`

where T: [FromStr](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html) + [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html), \<T as [FromStr](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html)\>::[Err](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#associatedtype.Err): [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),

Returns a variable the application can’t run without, parsed into `T`.

``` rust
use laravel::config::Env;

let env = Env::default();
let stripe_key: String = env.require("STRIPE_KEY");

let error = env.validate().unwrap_err();
assert!(error.to_string().contains("`STRIPE_KEY` is required, but isn't set"));
```

When the variable is missing, `require` records the problem for [`Env::validate`](#method.validate "method laravel::config::Env::validate"), in the same list where [`get`](#method.get "method laravel::config::Env::get") records invalid values. The application then refuses to start and lists the variable with every other problem. Until validation runs, `require` returns `T`’s default for a missing or invalid variable.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#176)

#### `pub fn validate(&self) -> Result<(), InvalidEnv>`

Checks that every variable read so far was valid.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an [`InvalidEnv`](struct.InvalidEnv.md "struct laravel::config::InvalidEnv") that lists every problem recorded so far. A problem is a variable set to a value that isn’t valid for the type it was read as, a [required](#method.require "method laravel::config::Env::require") variable that isn’t set, or a `.env` file that can’t be read.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#283)

### `impl Debug for Env`

Values are often secrets, so `Debug` shows only the names.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#284)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#27)

### `impl Default for Env`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#27)

#### `fn default() -> Env`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-EnvInternals-for-Env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#244)

### `impl EnvInternals for Env`

<a id="method.from_testing_dir"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#245)

#### `fn from_testing_dir(dir: &Path) -> Env`

Returns the process’s environment plus `.env.testing` in `dir` when it exists, or `.env` in `dir` otherwise. Process variables take precedence over the file.

<a id="method.is_set"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#252)

#### `fn is_set(&self, key: &str) -> bool`

Returns whether `key` is set to a non-blank value.

<a id="method.set_fallbacks"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#256)

#### `fn set_fallbacks<'a>( &mut self, vars: impl IntoIterator<Item = (&'a str, &'a str)>, )`

Inserts each `(key, value)` whose `key` is currently unset or blank.

<a id="method.record_problem"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#264)

#### `fn record_problem(&self, key: &str, message: String)`

Records a problem with `key`, such as a combination of variables a section can’t use, for [`Env::validate`](#method.validate "method laravel::config::Env::validate").

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#269)

### impl\<K, V\> [FromIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.FromIterator.html)\<[(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for [Env](struct.Env.md)

where K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>, V: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.from_iter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/env.rs#270)

#### `fn from_iter<I>(vars: I) -> Env`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = [(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\>,

Creates a value from an iterator. [Read more](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.FromIterator.html#tymethod.from_iter)
