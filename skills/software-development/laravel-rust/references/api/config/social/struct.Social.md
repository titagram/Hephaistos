> Laravel Rust 0.1.4 · `laravel::config::social::Social` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/social/struct.Social.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#41)

[laravel](../../index.md)::[config](../index.md)::[social](index.md)

# Struct Social 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#41)

``` rust
pub struct Social {
    pub clients: BTreeMap<String, Credentials>,
    pub github_url: String,
    pub microsoft_tenant: String,
}
```

Each social login provider’s OAuth client, and the settings of the built-in providers.

A provider reads its client from variables named after it: the `gitlab` provider reads `GITLAB_CLIENT_ID`, `GITLAB_CLIENT_SECRET`, and `GITLAB_REDIRECT_URI`. A `-` in the name reads as `_`, so `github-enterprise` reads `GITHUB_ENTERPRISE_CLIENT_ID`. A provider is configured only when both its client ID and its client secret are set.

| Field              | Variables                                                                     | Default              |
|--------------------|-------------------------------------------------------------------------------|----------------------|
| `clients`          | `{PROVIDER}_CLIENT_ID`, `{PROVIDER}_CLIENT_SECRET`, `{PROVIDER}_REDIRECT_URI` | None                 |
| `github_url`       | `GITHUB_URL`                                                                  | `https://github.com` |
| `microsoft_tenant` | `MICROSOFT_TENANT`                                                            | `common`             |

The `Debug` output never includes a secret.

``` rust
use laravel::config::Env;
use laravel::config::social::Social;

let social = Social::from_env(&Env::from_iter([
    ("GITHUB_CLIENT_ID", "Iv1.8a61f9b3a7aba766"),
    ("GITHUB_CLIENT_SECRET", "secret"),
    ("GITLAB_CLIENT_ID", "4f2c"),
    ("GITLAB_CLIENT_SECRET", "secret"),
]));

assert_eq!(social.client("github").unwrap().client_id, "Iv1.8a61f9b3a7aba766");
assert_eq!(social.client("gitlab").unwrap().client_id, "4f2c");
assert!(social.client("google").is_none());
assert_eq!(social.microsoft_tenant, "common");
```

<a id="fields"></a>

## Fields

<a id="structfield.clients"></a>

[§](#structfield.clients)`clients: `[<code>BTreeMap</code>](https://doc.rust-lang.org/nightly/alloc/collections/btree/map/struct.BTreeMap.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Credentials</code>](struct.Credentials.md)`>`

The OAuth clients, by provider name with each `-` written as `_`, such as `github` or `github_enterprise`. [`client`](#method.client "method laravel::config::social::Social::client") looks one up by the provider’s name.

<a id="structfield.github_url"></a>

[§](#structfield.github_url)`github_url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The GitHub server that the `github` provider logs users in with. Set it to a GitHub Enterprise Server’s address, or to a mock’s in browser tests. The provider then reads profiles from the server’s API at `/api/v3`.

<a id="structfield.microsoft_tenant"></a>

[§](#structfield.microsoft_tenant)`microsoft_tenant: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The Microsoft tenant that users log in through. Use `common` for work and personal accounts, `organizations` for work accounts, `consumers` for personal accounts, or a tenant’s ID or domain.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Social"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

### `impl Social`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

#### `pub fn from_env(env: &Env) -> Social`

Read the section from the environment, starting from its defaults.

| Field              | Variable                   | Default              |
|--------------------|----------------------------|----------------------|
| `clients`          | read by `clients_from_env` | the type’s default   |
| `github_url`       | `GITHUB_URL`               | `https://github.com` |
| `microsoft_tenant` | `MICROSOFT_TENANT`         | `common`             |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="impl-Social-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#58)

### `impl Social`

<a id="method.client"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#61)

#### `pub fn client(&self, provider: &str) -> Option<&Credentials>`

Returns the provider’s OAuth client, or `None` when its client ID or secret isn’t set.

<a id="method.env_prefix"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#67)

#### `pub fn env_prefix(provider: &str) -> String`

The prefix of the variables that the provider reads its client from, such as `GITLAB`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Social"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

### `impl Clone for Social`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

#### `fn clone(&self) -> Social`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Social"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

### `impl Debug for Social`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Social"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

### `impl Default for Social`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/social.rs#40)

#### `fn default() -> Social`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
