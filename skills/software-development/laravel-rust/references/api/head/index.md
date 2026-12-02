> Laravel Rust 0.1.4 · `laravel::head` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/head.rs#1)

[laravel](../index.md)

# Module head 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/head.rs#1)

Search engines and link previews read a page’s `<head>`, so each page needs its own title, description, and share image, on top of defaults for the whole site.

A [`Head`](struct.Head.md "struct laravel::head::Head") holds the title, description, canonical URL, robots rules, Open Graph and Twitter tags, icons, resource hints, alternates, feeds, custom tags, and JSON-LD. [`merge`](fn.merge.md "fn laravel::head::merge") adds to the current request’s head, and [`render`](fn.render.md "fn laravel::head::render") renders it. To learn more, check out the [head guide](../../manual/head.md).

The same [`Head`](struct.Head.md "struct laravel::head::Head") type describes every layer. The application sets defaults and error metadata with [`with_head`](../foundation/struct.ApplicationBuilder.md#method.with_head "method laravel::foundation::ApplicationBuilder::with_head"). A route adds its own with [`with_head`](../routing/struct.Route.md#method.with_head "method laravel::routing::Route::with_head"), and handlers and middleware add the page’s with [`merge`](fn.merge.md "fn laravel::head::merge"):

``` rust
use laravel::head::{self, Head, OgImage, OgType};
use laravel::view::{View, view};

pub async fn show() -> View {
    head::merge(
        Head::new()
            .title("Hello World")
            .description("The first post.")
            .og_type(OgType::Article)
            .og_image(OgImage::new("https://example.com/hero.jpg").alt("A sunrise").size(1200, 630)),
    );

    view("posts.show", ())
}
```

Layouts render the result with `{{ head() }}`. When several layers set a single value, such as the title, the highest layer’s value wins. A repeatable value, such as an Open Graph image, has a key that identifies it, so adding an entry with the same key replaces the earlier entry in place.

From lowest to highest, the layers are:

1.  The application’s name, as the title.
2.  The application’s defaults.
3.  The route’s head.
4.  The head that handlers and middleware merge.
5.  On an error page, the status reason as the title.
6.  On an error page, the application’s error metadata.

<a id="modules"></a>

## Modules

[schema](schema/index.md)  
JSON-LD structured data, added to a head with [`Head::schema`](struct.Head.md#method.schema "method laravel::head::Head::schema").

<a id="structs"></a>

## Structs

[AssertableHead](struct.AssertableHead.md)  
The `<title>`, `<meta>`, `<link>`, and JSON-LD tags of a response’s head, from [`TestResponse::assert_head`](../testing/struct.TestResponse.md#method.assert_head).

[Feed](struct.Feed.md)  
An RSS or Atom feed, for [`Head::feed`](struct.Head.md#method.feed "method laravel::head::Head::feed").

[Head](struct.Head.md)  
Metadata for a page’s `<head>`, for any layer: the defaults, a route group, a route, a handler, or an error page.

[HeadConfig](struct.HeadConfig.md)  
The application’s head layers, configured with [`ApplicationBuilder::with_head`](../foundation/struct.ApplicationBuilder.md#method.with_head) and a package’s [`Registrar::head`](../container/struct.Registrar.md#method.head).

[Icon](struct.Icon.md)  
An icon, for [`Head::icon`](struct.Head.md#method.icon "method laravel::head::Head::icon") and [`Head::apple_touch_icon`](struct.Head.md#method.apple_touch_icon "method laravel::head::Head::apple_touch_icon"). A URL converts into an `Icon`.

[Link](struct.Link.md)  
A `<link>` tag, for links without a method of their own.

[Meta](struct.Meta.md)  
A `<meta>` tag, for tags without a method of their own.

[OgAudio](struct.OgAudio.md)  
An Open Graph audio file, which renders as `og:audio` and its properties. A URL converts into an `OgAudio`.

[OgImage](struct.OgImage.md)  
An Open Graph image, which renders as `og:image` and its properties. A URL converts into an `OgImage`.

[OgVideo](struct.OgVideo.md)  
An Open Graph video, which renders as `og:video` and its properties. A URL converts into an `OgVideo`.

[TwitterImage](struct.TwitterImage.md)  
A Twitter card image, which renders as `twitter:image` and `twitter:image:alt`. A URL converts into a `TwitterImage`.

<a id="enums"></a>

## Enums

[ImagePreview](enum.ImagePreview.md)  
The largest image preview a search engine may show, for [`Robots::MaxImagePreview`](enum.Robots.md#variant.MaxImagePreview "variant laravel::head::Robots::MaxImagePreview").

[ImageType](enum.ImageType.md)  
An image’s MIME type.

[Media](enum.Media.md)  
A media query, for tags such as [`Head::theme_color_for`](struct.Head.md#method.theme_color_for "method laravel::head::Head::theme_color_for").

[OgType](enum.OgType.md)  
An Open Graph object type: `og:type`.

[Preload](enum.Preload.md)  
What a [preload](struct.Head.md#method.preload "method laravel::head::Head::preload") fetches: its `as` attribute.

[Robots](enum.Robots.md)  
A robots directive, for [`Head::robots`](struct.Head.md#method.robots "method laravel::head::Head::robots").

[TwitterCard](enum.TwitterCard.md)  
A Twitter card type: `twitter:card`.

<a id="traits"></a>

## Traits

[Paginated](trait.Paginated.md)  
A paginated collection that supplies canonical, previous, and next page links to `Head::paginated`.

<a id="functions"></a>

## Functions

[merge](fn.merge.md)  
Merges metadata into the current request’s head. Later calls win, so a handler can override what middleware merged. Error metadata takes precedence over both.

[render](fn.render.md)  
Renders the current head as HTML tags, for a template engine of your own. MiniJinja views call it as `{{ head() }}`. Outside of a request, it renders the defaults without a canonical link.
