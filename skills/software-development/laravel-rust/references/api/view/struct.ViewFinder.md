> Laravel Rust 0.1.4 · `laravel::view::ViewFinder` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.ViewFinder.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#19)

[laravel](../index.md)::[view](index.md)

# Struct ViewFinder 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#19)

``` rust
pub struct ViewFinder { /* private fields */ }
```

Finds view files by name, for engines that resolve the templates a template refers to. Get one from [`Template::finder`](struct.Template.md#method.finder "method laravel::view::Template::finder").

Names use dots for directories and leave out the extension. `users.index` is `resources/views/users/index.html`, or the file with another registered extension, tried in order. A name may also be a path with its extension, such as `users/index.html`. Views in a namespace, such as a package’s views, have names like `billing::invoice`. An application overrides them with its own files in `resources/views/vendor/billing`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ViewFinder"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#160)

### `impl ViewFinder`

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#182)

#### `pub fn find(&self, name: &str) -> Result<Arc<ViewFile>, ViewError>`

Finds a view’s file, with any registered extension. Outside debug mode, the finder looks up each name once and then returns the same file.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the name isn’t valid, its namespace isn’t registered, or no file matches it.

<a id="method.find_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#205)

#### `pub fn find_with( &self, name: &str, extensions: &[&str], ) -> Result<ViewFile, ViewError>`

Finds a view’s file with one of the given extensions. An engine uses `find_with` to find the templates that a template refers to, which must have the engine’s own extensions.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the name isn’t valid, its namespace isn’t registered, or no file matches it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ViewFinder"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#303)

### `impl Debug for ViewFinder`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/finder.rs#304)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
