> Laravel Rust 0.1.4 · `laravel::str::Str` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/str/trait.Str.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#30)

[laravel](../index.md)::[str](index.md)

# Trait Str 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#30)

``` rust
pub trait Str: Sealed {
    // Required methods
    fn snake(&self) -> String;
    fn kebab(&self) -> String;
    fn studly(&self) -> String;
    fn camel(&self) -> String;
    fn slug(&self) -> String;
    fn slug_with(&self, separator: &str) -> String;
    fn title(&self) -> String;
    fn headline(&self) -> String;
    fn upper_first(&self) -> String;
    fn lower_first(&self) -> String;
    fn split_upper(&self) -> Vec<&str>;
    fn plural(&self) -> String;
    fn singular(&self) -> String;
    fn ascii(&self) -> String;
    fn after(&self, search: &str) -> &str;
    fn after_last(&self, search: &str) -> &str;
    fn before(&self, search: &str) -> &str;
    fn before_last(&self, search: &str) -> &str;
    fn between(&self, from: &str, to: &str) -> &str;
    fn between_first(&self, from: &str, to: &str) -> &str;
    fn chop_start(&self, prefix: &str) -> &str;
    fn chop_end(&self, suffix: &str) -> &str;
    fn take(&self, count: usize) -> &str;
    fn start(&self, prefix: &str) -> String;
    fn finish(&self, cap: &str) -> String;
    fn replace_last(&self, search: &str, replace: &str) -> String;
    fn replace_start(&self, search: &str, replace: &str) -> String;
    fn replace_end(&self, search: &str, replace: &str) -> String;
    fn swap(&self, replacements: &[(&str, &str)]) -> String;
    fn resembles(&self, pattern: &str) -> bool;
    fn limit(&self, limit: usize) -> String;
    fn limit_with(&self, limit: usize, end: &str) -> String;
    fn words(&self, words: usize) -> String;
    fn words_with(&self, words: usize, end: &str) -> String;
    fn word_count(&self) -> usize;
    fn excerpt(&self, phrase: &str, radius: usize) -> Option<String>;
    fn word_wrap(&self, width: usize) -> String;
    fn squish(&self) -> String;
    fn deduplicate(&self, character: char) -> String;
    fn mask(&self, character: char, range: impl RangeBounds<usize>) -> String;
    fn pad_start(&self, width: usize, pad: char) -> String;
    fn pad_end(&self, width: usize, pad: char) -> String;
    fn pad_both(&self, width: usize, pad: char) -> String;
    fn digits(&self) -> String;
}
```

String helpers for every `str`, such as case conversions, slugs, substrings, shortening, padding, and plurals.

``` rust
use laravel::str::Str;

let name = String::from("Blog Post Title");

assert_eq!(name.snake(), "blog_post_title");
assert_eq!(name.camel(), "blogPostTitle");
assert_eq!("app/Http/Kernel.rs".after_last("/"), "Kernel.rs");
```

Lengths, positions, and widths count characters, not bytes.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.snake"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#37)

#### `fn snake(&self) -> String`

Converts the string to snake case, splitting words before each capital letter and at whitespace.

`BlogPostTitle` and `Blog Post Title` both become `blog_post_title`. A string of lowercase letters stays as it is.

<a id="tymethod.kebab"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#41)

#### `fn kebab(&self) -> String`

Converts the string to kebab case, so `BlogPostTitle` becomes `blog-post-title`.

<a id="tymethod.studly"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#46)

#### `fn studly(&self) -> String`

Converts the string to studly case, also called Pascal case, splitting words at whitespace, `-`, and `_`. `blog_post_title` becomes `BlogPostTitle`.

<a id="tymethod.camel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#50)

#### `fn camel(&self) -> String`

Converts the string to camel case, so `blog_post_title` becomes `blogPostTitle`.

<a id="tymethod.slug"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#57)

#### `fn slug(&self) -> String`

Returns a URL-friendly slug with words joined by `-`.

`Hello World!` becomes `hello-world`, and `user@host` becomes `user-at-host`. The slug keeps letters and digits as they are, accents included, and drops other characters.

<a id="tymethod.slug_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#62)

#### `fn slug_with(&self, separator: &str) -> String`

Returns a slug with words joined by `separator`, so `"Hello World".slug_with("_")` returns `hello_world`.

<a id="tymethod.title"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#70)

#### `fn title(&self) -> String`

Converts the string to title case, with each word’s first letter in uppercase and the rest in lowercase, so `a nice title` becomes `A Nice Title`.

A word starts after any character that isn’t a letter, a digit, or an apostrophe, so `o'neil's first-class` becomes `O'neil's First-Class`.

<a id="tymethod.headline"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#77)

#### `fn headline(&self) -> String`

Splits the string into words at whitespace, `-`, `_`, and capitals, then joins them with spaces in title case.

`email_notification_sent` and `EmailNotificationSent` both become `Email Notification Sent`.

<a id="tymethod.upper_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#81)

#### `fn upper_first(&self) -> String`

Converts the first letter to uppercase, so `taylor otwell` becomes `Taylor otwell`.

<a id="tymethod.lower_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#85)

#### `fn lower_first(&self) -> String`

Converts the first letter to lowercase, so `Taylor` becomes `taylor`.

<a id="tymethod.split_upper"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#90)

#### `fn split_upper(&self) -> Vec<&str>`

Splits the string before each uppercase letter, so `laravelFramework` becomes `["laravel", "Framework"]`.

<a id="tymethod.plural"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#98)

#### `fn plural(&self) -> String`

Returns the plural of an English word, or of the last word in a name, keeping its case.

`post` becomes `posts`, `child` becomes `children`, and `BlogPost` becomes `BlogPosts`. A word that’s already plural stays as it is. So do uncountable words, such as `sheep`, and words that end in a letter outside ASCII, such as `café`.

<a id="tymethod.singular"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#103)

#### `fn singular(&self) -> String`

Returns the singular of an English word, or of the last word in a name, following the same rules as [`plural`](../prelude/trait.Str.md#tymethod.plural "method laravel::prelude::Str::plural"). `categories` becomes `category`.

<a id="tymethod.ascii"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#107)

#### `fn ascii(&self) -> String`

Transliterates the string to ASCII, so `Ünïcödé` becomes `Unicode`.

<a id="tymethod.after"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#112)

#### `fn after(&self, search: &str) -> &str`

Returns what follows the first `search`, or the whole string when it doesn’t contain `search`. `"app/Http/Kernel".after("/")` returns `Http/Kernel`.

<a id="tymethod.after_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#117)

#### `fn after_last(&self, search: &str) -> &str`

Returns what follows the last `search`, or the whole string when it doesn’t contain `search`. `"app/Http/Kernel".after_last("/")` returns `Kernel`.

<a id="tymethod.before"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#122)

#### `fn before(&self, search: &str) -> &str`

Returns what comes before the first `search`, or the whole string when it doesn’t contain `search`. `"app/Http/Kernel".before("/")` returns `app`.

<a id="tymethod.before_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#127)

#### `fn before_last(&self, search: &str) -> &str`

Returns what comes before the last `search`, or the whole string when it doesn’t contain `search`. `"app/Http/Kernel".before_last("/")` returns `app/Http`.

<a id="tymethod.between"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#134)

#### `fn between(&self, from: &str, to: &str) -> &str`

Returns what’s between the first `from` and the last `to` after it, so `"[a] and [b]".between("[", "]")` returns `a] and [b`.

It returns the whole string when `from` or `to` is empty.

<a id="tymethod.between_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#139)

#### `fn between_first(&self, from: &str, to: &str) -> &str`

Returns what’s between the first `from` and the first `to` after it, so `"[a] and [b]".between_first("[", "]")` returns `a`.

<a id="tymethod.chop_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#144)

#### `fn chop_start(&self, prefix: &str) -> &str`

Removes one `prefix` from the start of the string, if it’s there, so `"https://laravel.com".chop_start("https://")` returns `laravel.com`.

<a id="tymethod.chop_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#149)

#### `fn chop_end(&self, suffix: &str) -> &str`

Removes one `suffix` from the end of the string, if it’s there, so `"app/Models/Photograph.rs".chop_end(".rs")` returns `app/Models/Photograph`.

<a id="tymethod.take"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#154)

#### `fn take(&self, count: usize) -> &str`

Returns the first `count` characters, so `"Build something amazing!".take(5)` returns `Build`.

<a id="tymethod.start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#159)

#### `fn start(&self, prefix: &str) -> String`

Makes the string start with a single `prefix`. `"this/string".start("/")` and `"//this/string".start("/")` both return `/this/string`.

<a id="tymethod.finish"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#164)

#### `fn finish(&self, cap: &str) -> String`

Makes the string end with a single `cap`. `"this/string".finish("/")` and `"this/string//".finish("/")` both return `this/string/`.

<a id="tymethod.replace_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#169)

#### `fn replace_last(&self, search: &str, replace: &str) -> String`

Replaces the last `search`, so `"the fox the dog".replace_last("the", "a")` returns `the fox a dog`.

<a id="tymethod.replace_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#174)

#### `fn replace_start(&self, search: &str, replace: &str) -> String`

Replaces `search` only when the string starts with it, so `"Hello World".replace_start("Hello", "Laravel")` returns `Laravel World`.

<a id="tymethod.replace_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#179)

#### `fn replace_end(&self, search: &str, replace: &str) -> String`

Replaces `search` only when the string ends with it, so `"Hello World".replace_end("World", "Laravel")` returns `Hello Laravel`.

<a id="tymethod.swap"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#187)

#### `fn swap(&self, replacements: &[(&str, &str)]) -> String`

Replaces each key with its value in a single pass, trying longer keys first, so a replacement is never replaced again.

`"Tacos are great!".swap(&[("Tacos", "Burritos"), ("great", "fantastic")])` returns `Burritos are fantastic!`.

<a id="tymethod.resembles"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#194)

#### `fn resembles(&self, pattern: &str) -> bool`

Returns whether the string matches a pattern in which `*` stands for any characters, including none. `"posts/1/edit".resembles("posts/*")` returns `true`.

Matching is case-sensitive.

<a id="tymethod.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#201)

#### `fn limit(&self, limit: usize) -> String`

Cuts the string to `limit` characters and ends it with `...` when it was longer, so `"The quick brown fox".limit(9)` returns `The quick...`.

The `...` doesn’t count toward the limit, and `limit` trims whitespace before it.

<a id="tymethod.limit_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#205)

#### `fn limit_with(&self, limit: usize, end: &str) -> String`

Cuts the string to `limit` characters and ends it with `end` when it was longer.

<a id="tymethod.words"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#211)

#### `fn words(&self, words: usize) -> String`

Cuts the string to `words` words and ends it with `...` when there were more, so `"Perfectly balanced, as all things should be.".words(3)` returns `Perfectly balanced, as...`.

<a id="tymethod.words_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#215)

#### `fn words_with(&self, words: usize, end: &str) -> String`

Cuts the string to `words` words and ends it with `end` when there were more.

<a id="tymethod.word_count"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#219)

#### `fn word_count(&self) -> usize`

Returns the number of words, counting words separated by whitespace.

<a id="tymethod.excerpt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#227)

#### `fn excerpt(&self, phrase: &str, radius: usize) -> Option<String>`

Returns the text around the first match of `phrase`, ignoring case, with up to `radius` characters on each side and `...` where the text is cut.

`"This is my name".excerpt("my", 3)` returns `...is my na...`. It returns `None` when the string doesn’t contain `phrase`.

<a id="tymethod.word_wrap"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#232)

#### `fn word_wrap(&self, width: usize) -> String`

Breaks the string into lines at spaces, so each line is at most `width` characters where its words allow. A word longer than `width` gets a line of its own.

<a id="tymethod.squish"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#237)

#### `fn squish(&self) -> String`

Trims the string and replaces each run of whitespace with a single space, so `" laravel framework "` becomes `laravel framework`.

<a id="tymethod.deduplicate"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#242)

#### `fn deduplicate(&self, character: char) -> String`

Replaces each run of `character` with a single `character`, so `"The Laravel Framework".deduplicate(' ')` returns `The Laravel Framework`.

<a id="tymethod.mask"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#249)

#### `fn mask(&self, character: char, range: impl RangeBounds<usize>) -> String`

Replaces the characters in `range` with `character`, so `"taylor@example.com".mask('*', 3..)` returns `tay***************`.

The range counts characters, and `mask` ignores positions past the end.

<a id="tymethod.pad_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#254)

#### `fn pad_start(&self, width: usize, pad: char) -> String`

Pads the start of the string with `pad` to `width` characters, so `"42".pad_start(5, '0')` returns `00042`.

<a id="tymethod.pad_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#258)

#### `fn pad_end(&self, width: usize, pad: char) -> String`

Pads the end of the string with `pad` to `width` characters.

<a id="tymethod.pad_both"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#263)

#### `fn pad_both(&self, width: usize, pad: char) -> String`

Pads both sides of the string with `pad` to `width` characters, putting any extra character at the end. `"James".pad_both(10, '_')` returns `__James___`.

<a id="tymethod.digits"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#267)

#### `fn digits(&self) -> String`

Returns only the string’s ASCII digits, so `"(555) 123-4567".digits()` returns `5551234567`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Str-for-str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#270)

### `impl Str for str`

<a id="method.snake"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#271)

#### `fn snake(&self) -> String`

<a id="method.kebab"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#275)

#### `fn kebab(&self) -> String`

<a id="method.studly"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#279)

#### `fn studly(&self) -> String`

<a id="method.camel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#285)

#### `fn camel(&self) -> String`

<a id="method.slug"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#289)

#### `fn slug(&self) -> String`

<a id="method.slug_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#293)

#### `fn slug_with(&self, separator: &str) -> String`

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#297)

#### `fn title(&self) -> String`

<a id="method.headline"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#301)

#### `fn headline(&self) -> String`

<a id="method.upper_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#305)

#### `fn upper_first(&self) -> String`

<a id="method.lower_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#309)

#### `fn lower_first(&self) -> String`

<a id="method.split_upper"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#313)

#### `fn split_upper(&self) -> Vec<&str>`

<a id="method.plural"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#317)

#### `fn plural(&self) -> String`

<a id="method.singular"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#321)

#### `fn singular(&self) -> String`

<a id="method.ascii"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#325)

#### `fn ascii(&self) -> String`

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#329)

#### `fn after(&self, search: &str) -> &str`

<a id="method.after_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#336)

#### `fn after_last(&self, search: &str) -> &str`

<a id="method.before"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#343)

#### `fn before(&self, search: &str) -> &str`

<a id="method.before_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#350)

#### `fn before_last(&self, search: &str) -> &str`

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#357)

#### `fn between(&self, from: &str, to: &str) -> &str`

<a id="method.between_first"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#364)

#### `fn between_first(&self, from: &str, to: &str) -> &str`

<a id="method.chop_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#371)

#### `fn chop_start(&self, prefix: &str) -> &str`

<a id="method.chop_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#375)

#### `fn chop_end(&self, suffix: &str) -> &str`

<a id="method.take"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#379)

#### `fn take(&self, count: usize) -> &str`

<a id="method.start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#383)

#### `fn start(&self, prefix: &str) -> String`

<a id="method.finish"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#390)

#### `fn finish(&self, cap: &str) -> String`

<a id="method.replace_last"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#397)

#### `fn replace_last(&self, search: &str, replace: &str) -> String`

<a id="method.replace_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#404)

#### `fn replace_start(&self, search: &str, replace: &str) -> String`

<a id="method.replace_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#411)

#### `fn replace_end(&self, search: &str, replace: &str) -> String`

<a id="method.swap"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#418)

#### `fn swap(&self, replacements: &[(&str, &str)]) -> String`

<a id="method.resembles"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#422)

#### `fn resembles(&self, pattern: &str) -> bool`

<a id="method.limit"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#426)

#### `fn limit(&self, limit: usize) -> String`

<a id="method.limit_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#430)

#### `fn limit_with(&self, limit: usize, end: &str) -> String`

<a id="method.words"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#434)

#### `fn words(&self, words: usize) -> String`

<a id="method.words_with"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#438)

#### `fn words_with(&self, words: usize, end: &str) -> String`

<a id="method.word_count"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#442)

#### `fn word_count(&self) -> usize`

<a id="method.excerpt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#446)

#### `fn excerpt(&self, phrase: &str, radius: usize) -> Option<String>`

<a id="method.word_wrap"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#450)

#### `fn word_wrap(&self, width: usize) -> String`

<a id="method.squish"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#454)

#### `fn squish(&self) -> String`

<a id="method.deduplicate"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#458)

#### `fn deduplicate(&self, character: char) -> String`

<a id="method.mask"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#462)

#### `fn mask(&self, character: char, range: impl RangeBounds<usize>) -> String`

<a id="method.pad_start"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#466)

#### `fn pad_start(&self, width: usize, pad: char) -> String`

<a id="method.pad_end"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#470)

#### `fn pad_end(&self, width: usize, pad: char) -> String`

<a id="method.pad_both"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#474)

#### `fn pad_both(&self, width: usize, pad: char) -> String`

<a id="method.digits"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/str/mod.rs#478)

#### `fn digits(&self) -> String`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
