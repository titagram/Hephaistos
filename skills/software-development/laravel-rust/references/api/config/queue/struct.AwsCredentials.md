> Laravel Rust 0.1.4 · `laravel::config::queue::AwsCredentials` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.AwsCredentials.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#627)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct AwsCredentials 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#627)

``` rust
pub struct AwsCredentials {
    pub key: String,
    pub secret: String,
    pub token: Option<String>,
}
```

An AWS access key. The `Debug` output shows only the key’s ID.

<a id="fields"></a>

## Fields

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The access key’s ID.

<a id="structfield.secret"></a>

[§](#structfield.secret)`secret: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The secret access key.

<a id="structfield.token"></a>

[§](#structfield.token)`token: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

A session token, for temporary credentials.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-AwsCredentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

### `impl Clone for AwsCredentials`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

#### `fn clone(&self) -> AwsCredentials`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-AwsCredentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#636)

### `impl Debug for AwsCredentials`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#637)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-AwsCredentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

### `impl Eq for AwsCredentials`

<a id="impl-PartialEq-for-AwsCredentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

### `impl PartialEq for AwsCredentials`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

#### `fn eq(&self, other: &AwsCredentials) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-AwsCredentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#626)

### `impl StructuralPartialEq for AwsCredentials`
