> Laravel Rust 0.1.4 · `laravel::config::filesystems::S3Credentials` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/filesystems/struct.S3Credentials.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#171)

[laravel](../../index.md)::[config](../index.md)::[filesystems](index.md)

# Struct S3Credentials 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#171)

``` rust
pub struct S3Credentials {
    pub access_key: String,
    pub secret_key: String,
    pub session_token: Option<String>,
}
```

The credentials that an S3 or Laravel Cloud disk signs its requests with. The `Debug` output never includes them.

An S3 disk without credentials uses the AWS SDK’s default credential chain, such as an instance role.

<a id="fields"></a>

## Fields

<a id="structfield.access_key"></a>

[§](#structfield.access_key)`access_key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The access key ID, read from `AWS_ACCESS_KEY_ID`.

<a id="structfield.secret_key"></a>

[§](#structfield.secret_key)`secret_key: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The secret access key, read from `AWS_SECRET_ACCESS_KEY`.

<a id="structfield.session_token"></a>

[§](#structfield.session_token)`session_token: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The session token for temporary credentials, read from `AWS_SESSION_TOKEN`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-S3Credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#170)

### `impl Clone for S3Credentials`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#170)

#### `fn clone(&self) -> S3Credentials`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-S3Credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#180)

### `impl Debug for S3Credentials`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/filesystems.rs#181)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
