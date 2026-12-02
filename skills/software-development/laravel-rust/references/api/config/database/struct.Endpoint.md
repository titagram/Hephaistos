> Laravel Rust 0.1.4 · `laravel::config::database::Endpoint` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/database/struct.Endpoint.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#548)

[laravel](../../index.md)::[config](../index.md)::[database](index.md)

# Struct Endpoint 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#548)

``` rust
pub struct Endpoint {
    pub hosts: Vec<Host>,
}
```

Where a connection’s reads or writes go instead of the connection’s source: one or more hosts, tried in random order.

Each [`Host`](enum.Host.md "enum laravel::config::database::Host") is either an address, which replaces the source’s host and keeps its credentials, database, and options, or a URL, which replaces the source. An endpoint without hosts connects to the source. Reads and writes share the connection’s pool settings and initialization SQL.

``` rust
use laravel::config::database::{ConnectionConfig, Endpoint, Host};

let mut connection = ConnectionConfig::new("postgres://app:secret@primary/app");
connection.read = Some(Endpoint::hosts(["replica-1", "replica-2:6432"]));
connection.sticky = true;

let mixed: Endpoint = "replica-1:5432,postgres://reader:secret@replica-2/app".parse().unwrap();
assert!(matches!(mixed.hosts[1], Host::Url(_)));
```

<a id="fields"></a>

## Fields

<a id="structfield.hosts"></a>

[§](#structfield.hosts)`hosts: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Host</code>](enum.Host.md)`>`

The hosts to connect to, tried in random order.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#553)

### `impl Endpoint`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#555)

#### `pub fn new(url: impl Into<String>) -> Endpoint`

Returns an endpoint that connects to another URL, such as a URL with different credentials.

<a id="method.hosts"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#563)

#### `pub fn hosts(addresses: impl IntoIterator<Item = impl Into<String>>) -> Endpoint`

Returns an endpoint that connects to other PostgreSQL or MySQL hosts, such as `replica-1` or `10.0.0.6:5432`, and keeps the source’s credentials, database, and options.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

### `impl Clone for Endpoint`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

#### `fn clone(&self) -> Endpoint`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

### `impl Debug for Endpoint`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

### `impl Default for Endpoint`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#547)

#### `fn default() -> Endpoint`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-FromStr-for-Endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#577)

### `impl FromStr for Endpoint`

Parses a comma-separated list of hosts, as `DB_READ_HOSTS` holds them. An entry that contains `://` is a [`Host::Url`](enum.Host.md#variant.Url "variant laravel::config::database::Host::Url"), and any other entry is a [`Host::Address`](enum.Host.md#variant.Address "variant laravel::config::database::Host::Address"). Spaces around entries and empty entries are left out. Parsing never fails, so an invalid entry fails when the connection first connects to it.

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#578)

#### `type Err = !`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/database.rs#580)

#### `fn from_str(list: &str) -> Result<Endpoint, <Endpoint as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)
