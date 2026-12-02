> Laravel Rust 0.1.4 · `laravel::head::Head` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.Head.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#50)

[laravel](../index.md)::[head](index.md)

# Struct Head 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#50)

``` rust
pub struct Head { /* private fields */ }
```

Metadata for a page’s `<head>`, for any layer: the defaults, a route group, a route, a handler, or an error page.

Every method takes the head by value and returns it. A head is plain data, so two heads never share state:

``` rust
use laravel::head::{Head, Robots};

let head = Head::new()
    .title("About")
    .description("Who we are.")
    .canonical()
    .robots([Robots::Index, Robots::Follow]);
```

Each tag has one entry. [`description`](#method.description "method laravel::head::Head::description") and `meta("description", ..)` write the same entry, so the later call wins and only one tag renders.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#77)

### `impl Head`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#79)

#### `pub fn new() -> Head`

An empty head.

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#85)

#### `pub fn title(self, title: impl Into<String>) -> Head`

Sets the `<title>`. Unless the title is in the defaults, it renders through the [title template](#method.title_template "method laravel::head::Head::title_template"), such as `About · Laravel`.

<a id="method.exact_title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#91)

#### `pub fn exact_title(self, title: impl Into<String>) -> Head`

Sets the `<title>` exactly as written, without the title template.

<a id="method.title_template"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#111)

#### `pub fn title_template(self, template: impl Into<String>) -> Head`

Sets the template that titles render through. The defaults’ own title and exact titles skip the template. `%s` stands for the page’s title, and the highest layer’s template wins. Without a template, a title renders as `%s · {app name}`, such as `About · Laravel`. A template of `%s` renders titles as written:

``` rust
use laravel::head::Head;

let defaults = Head::new().title_template("%s | Laravel News");
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the template doesn’t contain `%s` exactly once.

<a id="method.description"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#126)

#### `pub fn description(self, description: impl Into<String>) -> Head`

Sets `<meta name="description">`. Open Graph and Twitter descriptions fall back to it.

<a id="method.canonical"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#136)

#### `pub fn canonical(self) -> Head`

Adds a canonical link to the current page’s URL, without its query string. The URL starts with the request’s origin, as [`url::to`](../url/fn.to.md "fn laravel::url::to") URLs do. Outside a request, no link renders.

Error pages leave out the canonical link unless the error metadata from [`HeadConfig::errors`](struct.HeadConfig.md#method.errors "method laravel::head::HeadConfig::errors") or [`HeadConfig::error`](struct.HeadConfig.md#method.error "method laravel::head::HeadConfig::error") sets one.

<a id="method.canonical_with_query"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#152)

#### `pub fn canonical_with_query( self, kept: impl IntoIterator<Item = impl AsRef<str>>, ) -> Head`

Adds a canonical link to the current page’s URL that keeps only the listed query parameters, in the order listed. Listed parameters that the request doesn’t have are left out, and when none remain, the URL has no `?`. Otherwise, it works like [`canonical`](#method.canonical "method laravel::head::Head::canonical").

On `/blog?utm_source=news&page=2`, this links to `https://example.com/blog?page=2`:

``` rust
use laravel::head::Head;

let head = Head::new().canonical_with_query(["page"]);
```

<a id="method.canonical_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#161)

#### `pub fn canonical_url(self, url: impl Into<String>) -> Head`

Adds a canonical link to `url`. A path, such as `/about`, resolves against the request’s origin, as [`url::to`](../url/fn.to.md "fn laravel::url::to") does. Error pages leave this link out, as they do for [`canonical`](#method.canonical "method laravel::head::Head::canonical").

<a id="method.robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#167)

#### `pub fn robots(self, robots: impl IntoIterator<Item = Robots>) -> Head`

Sets `<meta name="robots">` from one directive or several, such as `robots(Robots::None)` or `robots([Robots::NoIndex, Robots::Follow])`.

<a id="method.hidden_from_robots"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#173)

#### `pub fn hidden_from_robots(self) -> Head`

Asks search engines not to index the page or follow its links, with `noindex, nofollow`.

<a id="method.og_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#178)

#### `pub fn og_type(self, kind: OgType) -> Head`

Sets `og:type`.

<a id="method.og_title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#183)

#### `pub fn og_title(self, title: impl Into<String>) -> Head`

Sets `og:title`. Without it, Open Graph uses the page’s title.

<a id="method.og_description"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#188)

#### `pub fn og_description(self, description: impl Into<String>) -> Head`

Sets `og:description`. Without it, Open Graph uses the page’s description.

<a id="method.og_site_name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#193)

#### `pub fn og_site_name(self, name: impl Into<String>) -> Head`

Sets `og:site_name`.

<a id="method.og_locale"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#198)

#### `pub fn og_locale(self, locale: impl Into<String>) -> Head`

Sets `og:locale`, such as `en_US`.

<a id="method.og_image"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#209)

#### `pub fn og_image(self, image: impl Into<OgImage>) -> Head`

Adds an Open Graph image, keyed by its URL as written. A page’s images replace the defaults’ images.

Crawlers need absolute URLs, so a path, such as `/hero.jpg`, resolves against the request’s origin when the head renders, as [`url::to`](../url/fn.to.md "fn laravel::url::to") does. Outside a request, the path resolves against `app.url`. The image’s secure URL, videos, audio files, and [`twitter_image`](#method.twitter_image "method laravel::head::Head::twitter_image") resolve the same way.

<a id="method.og_video"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#216)

#### `pub fn og_video(self, video: impl Into<OgVideo>) -> Head`

Adds an Open Graph video, keyed by its URL as written. A page’s videos replace the defaults’ videos. A path resolves against the request’s origin, as it does for [`og_image`](#method.og_image "method laravel::head::Head::og_image").

<a id="method.og_audio"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#223)

#### `pub fn og_audio(self, audio: impl Into<OgAudio>) -> Head`

Adds an Open Graph audio file, keyed by its URL as written. A page’s audio files replace the defaults’ audio files. A path resolves against the request’s origin, as it does for [`og_image`](#method.og_image "method laravel::head::Head::og_image").

<a id="method.twitter_card"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#229)

#### `pub fn twitter_card(self, card: TwitterCard) -> Head`

Sets `twitter:card`. Once a head has any Twitter tag, such as this one, missing Twitter tags fall back to the Open Graph and document tags.

<a id="method.twitter_site"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#234)

#### `pub fn twitter_site(self, handle: impl Into<String>) -> Head`

Sets `twitter:site` to the site’s handle, such as `@laravelphp`.

<a id="method.twitter_creator"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#239)

#### `pub fn twitter_creator(self, handle: impl Into<String>) -> Head`

Sets `twitter:creator` to the author’s handle.

<a id="method.twitter_title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#244)

#### `pub fn twitter_title(self, title: impl Into<String>) -> Head`

Sets `twitter:title`. Without it, Twitter uses `og:title`, and then the page’s title.

<a id="method.twitter_description"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#250)

#### `pub fn twitter_description(self, description: impl Into<String>) -> Head`

Sets `twitter:description`. Without it, Twitter uses `og:description`, and then the page’s description.

<a id="method.twitter_image"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#256)

#### `pub fn twitter_image(self, image: impl Into<TwitterImage>) -> Head`

Sets `twitter:image`. Without it, Twitter uses the first Open Graph image and its alt text. A path resolves against the request’s origin, as it does for [`og_image`](#method.og_image "method laravel::head::Head::og_image").

<a id="method.theme_color"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#261)

#### `pub fn theme_color(self, color: impl Into<String>) -> Head`

Sets `<meta name="theme-color">`.

<a id="method.theme_color_for"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#266)

#### `pub fn theme_color_for( self, media: impl Into<Media>, color: impl Into<String>, ) -> Head`

Sets `<meta name="theme-color">` for a media query, such as [`Media::Dark`](enum.Media.md#variant.Dark "variant laravel::head::Media::Dark").

<a id="method.application_name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#271)

#### `pub fn application_name(self, name: impl Into<String>) -> Head`

Sets `<meta name="application-name">`.

<a id="method.color_scheme"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#276)

#### `pub fn color_scheme(self, scheme: impl Into<String>) -> Head`

Sets `<meta name="color-scheme">`, such as `light dark`.

<a id="method.web_app_capable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#282)

#### `pub fn web_app_capable(self) -> Head`

Adds `<meta name="mobile-web-app-capable" content="yes">`, so that a page saved to the home screen opens without the browser’s interface.

<a id="method.icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#287)

#### `pub fn icon(self, icon: impl Into<Icon>) -> Head`

Adds an icon, keyed by its URL.

<a id="method.apple_touch_icon"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#292)

#### `pub fn apple_touch_icon(self, icon: impl Into<Icon>) -> Head`

Adds an Apple touch icon, keyed by its URL.

<a id="method.manifest"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#297)

#### `pub fn manifest(self, href: impl Into<String>) -> Head`

Sets the URL of the web app manifest.

<a id="method.preload"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#302)

#### `pub fn preload(self, href: impl Into<String>, destination: Preload) -> Head`

Preloads a resource that the page needs soon. A font preload also gets `crossorigin`.

<a id="method.prefetch"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#307)

#### `pub fn prefetch(self, href: impl Into<String>) -> Head`

Prefetches a resource that a later page may need.

<a id="method.preconnect"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#312)

#### `pub fn preconnect(self, href: impl Into<String>) -> Head`

Connects to an origin early, such as a font host.

<a id="method.dns_prefetch"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#317)

#### `pub fn dns_prefetch(self, href: impl Into<String>) -> Head`

Resolves an origin’s DNS early.

<a id="method.prev_page"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#324)

#### `pub fn prev_page(self, href: impl Into<String>) -> Head`

Links to the previous page of a paginated series. Pair it with [`canonical_with_query`](#method.canonical_with_query "method laravel::head::Head::canonical_with_query") so that each page has its own canonical URL.

<a id="method.next_page"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#329)

#### `pub fn next_page(self, href: impl Into<String>) -> Head`

Links to the next page of a paginated series.

<a id="method.paginated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#345)

#### `pub fn paginated(self, paginator: &impl Paginated) -> Head`

Sets pagination metadata from a paginator: a canonical URL preserving the paginator’s query parameter (such as `page` or `cursor`) along with `<link rel="prev">` and `<link rel="next">` links when present.

``` rust
use laravel::head::{self, Head};
use laravel::pagination::Paginator;

fn attach(products: &Paginator<String>) {
    head::merge(Head::new().paginated(products));
}
```

<a id="method.alternate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#358)

#### `pub fn alternate( self, locale: impl Into<String>, href: impl Into<String>, ) -> Head`

Links to the page in another language, keyed by its locale, such as `alternate("fr", "https://example.com/fr")`.

<a id="method.feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#363)

#### `pub fn feed(self, feed: Feed) -> Head`

Adds an RSS or Atom feed, keyed by its URL.

<a id="method.meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#377)

#### `pub fn meta(self, name: impl Into<String>, content: impl Into<String>) -> Head`

Adds a `<meta>` tag, keyed by its name. Open Graph names, such as `og:locale:alternate` and `article:author`, render with `property`, and other names render with `name`. A name that has its own method writes the same entry as that method, so `meta("og:image", url)` is the same as `og_image(url)`.

``` rust
use laravel::head::Head;

let head = Head::new().meta("format-detection", "telephone=no");
```

<a id="method.meta_tag"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#388)

#### `pub fn meta_tag(self, meta: Meta) -> Head`

Adds a `<meta>` tag with an attribute or media query of your choosing.

``` rust
use laravel::head::{Head, Media, Meta};

let head = Head::new().meta_tag(Meta::name("theme-color", "#111827").media(Media::Dark));
```

<a id="method.link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#394)

#### `pub fn link(self, link: Link) -> Head`

Adds a `<link>` tag. A link shares its key with the method that writes the same link, so a `canonical` link replaces the one from [`canonical`](#method.canonical "method laravel::head::Head::canonical").

<a id="method.schema"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#401)

#### `pub fn schema(self, schema: impl Schema) -> Head`

Adds JSON-LD structured data, keyed by its content. The schema serializes when you add it, and any problem with it is reported when the head renders. The [`head::schema`](schema/index.md "mod laravel::head::schema") module describes the built-in types.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

### `impl Clone for Head`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

#### `fn clone(&self) -> Head`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

### `impl Debug for Head`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Head"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

### `impl Default for Head`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#48)

#### `fn default() -> Head`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
