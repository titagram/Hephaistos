> Laravel Rust 0.1.4 · `laravel::head::merge` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/fn.merge.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#472)

[laravel](../index.md)::[head](index.md)

# Function merge 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#472)

``` rust
pub fn merge(head: impl Into<Head>)
```

Merges metadata into the current request’s head. Later calls win, so a handler can override what middleware merged. Error metadata takes precedence over both.

``` rust
use laravel::head::{self, Head};

pub async fn about() -> &'static str {
    head::merge(Head::new().title("About").description("Who we are."));

    "About"
}
```

Call `merge` before the response renders. Views and Inertia pages render when the handler returns.

`merge` takes anything that converts into a [`Head`](struct.Head.md "struct laravel::head::Head"), so a model can describe its own page:

``` rust
use laravel::head::{self, Head};

struct Post {
    title: String,
    excerpt: String,
}

impl From<&Post> for Head {
    fn from(post: &Post) -> Self {
        Head::new().title(&post.title).description(&post.excerpt)
    }
}

pub async fn show() -> &'static str {
    let post = Post {
        title: "Hello World".to_owned(),
        excerpt: "The first post.".to_owned(),
    };
    head::merge(&post);

    "Hello World"
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application, or when the application isn’t handling a request, such as in a queued job.
