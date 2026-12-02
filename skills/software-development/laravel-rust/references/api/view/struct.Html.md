> Laravel Rust 0.1.4 · `laravel::view::Html` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.Html.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#16)

[laravel](../index.md)::[view](index.md)

# Struct Html 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#16)

``` rust
pub struct Html(/* private fields */);
```

HTML markup that a response sends as `text/html`. It holds either a rendered [`View`](struct.View.md "struct laravel::view::View") or markup of your own from [`Html::raw`](#method.raw "associated function laravel::view::Html::raw").

In a view’s data, `Html` serializes as a plain string, so the template escapes it unless the template marks it safe, as `MiniJinja`’s `|safe` filter does. To pass markup to a view unescaped, use [`View::with_html`](struct.View.md#method.with_html "method laravel::view::View::with_html").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#18)

### `impl Html`

<a id="method.raw"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#21)

#### `pub fn raw(markup: impl Into<String>) -> Html`

Wrap markup to send as it is, without escaping. Use it only for markup you trust, because untrusted markup could inject scripts into the page.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#27)

#### `pub fn as_str(&self) -> &str`

The markup.

<a id="method.into_string"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#33)

#### `pub fn into_string(self) -> String`

The markup, as a `String`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl Clone for Html`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

#### `fn clone(&self) -> Html`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#44)

### `impl Debug for Html`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#45)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl Default for Html`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

#### `fn default() -> Html`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Display-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#38)

### `impl Display for Html`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl Eq for Html`

<a id="impl-From%3CAttributes%3E-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#169)

### `impl From<Attributes> for Html`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#170)

#### `fn from(attributes: Attributes) -> Html`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#368)

### `impl From<Html> for EventData`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#369)

#### `fn from(html: Html) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-AttributeValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#187)

### `impl From<Html> for AttributeValue`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/attributes.rs#188)

#### `fn from(html: Html) -> AttributeValue`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#383)

### `impl From<Html> for Body`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#384)

#### `fn from(html: Html) -> Body`

Converts to this type from the input type.

<a id="impl-Hash-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl Hash for Html`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-IntoResponse-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#56)

### `impl IntoResponse for Html`

<a id="method.into_response"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#57)

#### `fn into_response(self) -> Response`

Turn this into a [`Response`](../http/struct.Response.md "struct laravel::http::Response"). [Read more](../http/trait.IntoResponse.md#tymethod.into_response)

<a id="method.with_status"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#78)

#### `fn with_status(self, status: impl IntoStatusCode) -> Response`

Respond with another status, such as `201` or `StatusCode::CREATED`. [Read more](../http/trait.IntoResponse.md#method.with_status)

<a id="method.with_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#91)

#### `fn with_cookie(self, cookie: impl Into<Cookie>) -> Response`

Send a cookie with this response, replacing any cookie the response already sends with the same name, path, and domain. [Read more](../http/trait.IntoResponse.md#method.with_cookie)

<a id="method.without_cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#104)

#### `fn without_cookie(self, cookie: impl Into<Removal>) -> Response`

Remove a browser cookie. Pass the cookie’s name, or a [`Cookie`](../cookie/struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that set it. [Read more](../http/trait.IntoResponse.md#method.without_cookie)

<a id="method.with_header"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#111)

#### `fn with_header<K, V>(self, name: K, value: V) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send a header with the response, replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="method.with_headers"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/into_response.rs#122)

#### `fn with_headers<K, V>( self, headers: impl IntoIterator<Item = (K, V)>, ) -> Response`

where K: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderName](https://docs.rs/laravel-rust/0.1.4/laravel/http/header/struct.HeaderName.html)\>, V: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<[HeaderValue](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.HeaderValue.html)\>,

Send several headers with the response, each replacing any header with the same name. A name or value that isn’t a valid header makes the response a `500` error.

<a id="impl-PartialEq-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl PartialEq for Html`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

#### `fn eq(&self, other: &Html) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl Serialize for Html`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Html"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/html.rs#14)

### `impl StructuralPartialEq for Html`
