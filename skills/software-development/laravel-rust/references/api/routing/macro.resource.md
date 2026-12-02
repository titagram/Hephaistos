> Laravel Rust 0.1.4 · `laravel::routing::resource` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/macro.resource.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#63)

[laravel](../index.md)::[routing](index.md)

# Macro resource 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#63)

``` rust
resource!() { /* proc-macro */ }
```

Register a module of handlers as a resource, such as `resource!(photos)`.

The macro registers the routes on the variable named `route`, which is usually the routes function’s argument.

Each public function in the module that has an action’s name gets that action’s route. The actions are `index`, `create`, `store`, `show`, `edit`, `update`, and `destroy`. The macro ignores the module’s other functions.

The macro names the resource after the module’s path. It drops a leading `crate`, `self`, or `super`, drops everything up to the last `handlers` module, and writes underscores as dashes. For example, `blog_posts` routes `/blog-posts`, and `handlers::photos::comments` is nested in `photos`, at `/photos/{photo}/comments`.

``` rust
use laravel::routing::{Router, resource};

mod photos {
    pub async fn index() -> &'static str { "Photos" }
    pub async fn show() -> &'static str { "A photo" }
}

fn routes(route: &mut Router) {
    // GET /photos and GET /photos/{photo}...
    resource!(photos);
}
```

To register only some actions, list them as in a `use` declaration, such as `resource!(photos::{index, show})`. A listed name that isn’t an action fails to compile, and so does a name listed twice. The macro returns the [`ResourceRoutes`](struct.ResourceRoutes.md "struct laravel::routing::ResourceRoutes"), so you can rename the resource, leave actions out, or add middleware.

This listing fails to compile because `publish` isn’t an action:

[ⓘ](macro.resource.md)

``` rust
mod photos {
    pub async fn publish() {}
}

fn routes(route: &mut Router) {
    resource!(photos::{publish});
}
```
