> Laravel Rust 0.1.4 · `laravel::config::reverb::Tls` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/struct.Tls.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#56)

[laravel](../../index.md)::[config](../index.md)::[reverb](index.md)

# Struct Tls 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#56)

``` rust
pub struct Tls {
    pub certificate: PathBuf,
    pub key: Option<PathBuf>,
}
```

The certificate the Reverb server proves its identity with. A relative path resolves against the application’s [base path](../app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path").

<a id="fields"></a>

## Fields

<a id="structfield.certificate"></a>

[§](#structfield.certificate)`certificate: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The PEM file holding the certificate, followed by any intermediate certificates.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)`>`

The PEM file holding the certificate’s private key. `None` reads the key from the certificate’s file.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Tls"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

### `impl Clone for Tls`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

#### `fn clone(&self) -> Tls`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Tls"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

### `impl Debug for Tls`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Tls"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

### `impl Eq for Tls`

<a id="impl-PartialEq-for-Tls"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

### `impl PartialEq for Tls`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

#### `fn eq(&self, other: &Tls) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Tls"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#55)

### `impl StructuralPartialEq for Tls`
